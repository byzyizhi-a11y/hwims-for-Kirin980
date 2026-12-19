# EMUI IMS 注册机制完整分析（基于 LYA-AL10 EMUI 9.1 反编译源码）

分析对象（工作区反编译产物）：

| 来源 | 路径 |
|---|---|
| HwIms 应用（`com.huawei.ims`） | `emui-dex/HwIms-smali` |
| TeleService（`com.android.phone`） | `emui-smali/TeleService` |
| Telephony-common（EMUI） | `emui-dex/TeleCommon-smali` |
| hwTelephony-common（EMUI） | `emui-dex/hwTele-smali` |
| hwframework | `emui-dex/hwfw-smali` |

---

## 1. 结论先行

**EMUI 的 AP 侧不做 SIP 注册。** SIP REGISTER 由 **modem（Balong）内部的 IMS 协议栈**完成。AP 侧只负责三件事：

1. **配置 modem**：IMS 开关、域、语音域偏好、DM/OMA-DM 参数、APN；
2. **提供 HwIms 作为 ImsService**：负责 MMTEL 通话控制、SMS over IMS、VT 能力；
3. **读取并上报 modem 的注册状态**：modem → RIL → HwIms → framework → `Phone.isImsRegistered`。

EMUI 里所有“注册”相关的方法要么是配置，要么是状态读取，**没有任何 AP 侧发起注册的调用**。

---

## 2. 开机时的配置链

### 2.1 射频打开后：查询并同步 IMS 开关

```
RIL 上报 radio state on
  → HwRILReferenceImpl.handleUnsolicitedRadioStateChanged(Z, Context)      [hwTele:530]
      → getModemImsSwitch(Message)                                          [HwRILReferenceImpl:4066]
          → IRadio@2.0.getImsSwitch(slot)                                   [HwRILReferenceImpl$3]
      → 响应回调 HwRILReferenceImpl$1                                       [HwRILReferenceImpl$1:539]
          → handleImsSwitch(modemImsStatus)                                 [HwRILReferenceImpl:451]
              → 比较 AP 侧设置 getImsSwitch() 与 modem 状态
              → 不一致则 setImsSwitch(on, true)                             [HwRILReferenceImpl:489]
                  → Settings.System.putInt("hw_volte_user_switch[_0/_1]", on)
                  → IRadio@2.0.setImsSwitch(slot, on)                       [HwRILReferenceImpl$2:63]
                      → vendor RIL: RadioHisiImpl::setImsSwitch
                          → AT^IMSSWITCH=1
```

要点：

- 双 IMS 可用时（`HwImsManagerInner.isDualImsAvailable()` 为 true），每个卡槽用独立的设置键
  `HW_VOLTE_USER_SWITCH_DUALIMS[phoneId]`（即 `hw_volte_user_switch_0/1`）；否则用 `hw_volte_user_switch`。
- AP 侧“用户开关”来自 `HwImsManagerInner.isEnhanced4gLteModeSettingEnabledByUser(context, subId)`，
  也就是设置里的 VoLTE 开关。
- `HwRILReferenceImpl.handleImsSwitch` 还会打日志
  `handleImsSwitch and apImsStatus is : ... and modemImsStatus is : ...`。

### 2.2 IMS 域配置

```
Phone.setImsDomainConfig(int domainType)
  → AbstractGsmCdmaPhone.setImsDomainConfig(I)                              [TeleCommon:515]
      → GSMPhoneReference.setImsDomainConfig(I)                             [TeleCommon:7242]
          → CommandsInterface.setImsDomainConfig(I, Message)
              → AT^IMSDOMAINCFG=<domainType>
```

CMCC（3GPP）用 `domainType = 1`。

### 2.3 运营商配置门控

`PhoneGlobals.updateCarrierVolteState(Context, subId)`（TeleService:1632 起）：

- 读取 `carrier_volte_available_bool`；
- 要求 `PhoneGlobals.IS_VOLTE_ON` 为真；
- 非双 IMS 时只处理 4G 卡槽（`HwTelephonyManager.getDefault4GSlotId()`）；
- 对比 Settings 里保存的 ICCID（`last_iccid_safe` / `LAST_ICCID_SAFE_DUALIMS`）；
- **仅针对 CT（电信）卡**、用户开了 VoLTE 且 ICCID 变化时调用 `Phone.setImsSwitch(false)` 关闭
  （源码注释 `close volte switch`），见 PhoneGlobals:3494。

也就是说：**普通 CMCC 卡的开机流程并不会在这里调用 `setImsSwitch(true)`**，开关同步发生在 2.1 的
radio-state → getModemImsSwitch → handleImsSwitch 路径。

### 2.4 OMA-DM 下发（P-CSCF 的备用来源）

`ro.config.hw_support_omadm=true` 时，HwIms 的广播接收器启用：

```
com.android.server.dm.BROADCAST_DMSYNCSERVICE_TO_IMS
  → HwImsServiceImpl$2.onReceive                                       [HwImsServiceImpl$2:343]
      → processDMBroadcast(type, data)                                  [HwImsServiceImpl:3061]
          packed-switch type 1..9:
            type 1 → ImsRIL.setDMPCSCF(data)   → IRadioIms.setDmPcscf → AT^IMSPCSCF
            type 2 → ImsRIL.setDMDYN(data)     → AT^DMDYN
            type 3 → ImsRIL.setDMTIMER(data)   → AT^DMTIMER
            type 4 → ImsRIL.setDMSMS(data)     → AT^IMSPSI
            type 5 → ImsRIL.getDMPCSCF()       → AT^IMSPCSCF?
            type 6 → ImsRIL.getDMTIMER()       → AT^DMTIMER?
            type 7 → ImsRIL.getDMDYN()         → AT^DMDYN?
            type 8 → ImsRIL.getDMSMS()         → AT^IMSPSI?
            type 9 → ImsRIL.getDMUSER()        → AT^DMUSER?
```

DM 的用途是把运营商 OMA-DM 下发的 P-CSCF / 动态参数写进 modem，作为 **PCO 之外的备用 P-CSCF 来源**。
它不是注册本身。

---

## 3. Modem 内部才是真正的注册

Balong modem 的 IMS 协议栈负责：

1. 建立 **IMS PDN**（modem 自己的 cid，P-CSCF discovery 标志为 1，会向网络请求 P-CSCF）；
2. 通过 PCO（或 DM 写入）获得 **P-CSCF**；
3. 用 DM/IMPI/IMPU 做 **SIP REGISTER**；
4. 通过 URC 把状态/错误上报给 AP。

我们设备上的实际 AT 交互（2026-11-28 日志）：

```
AT^IMSSWITCH=1            ← 2.1 的 setImsSwitch
AT^IMSDOMAINCFG=1         ← 2.2 的 setImsDomainConfig
AT+CEVDP=3                ← 语音域 PS preferred
AT^DMUSER? / AT^DMDYN?    ← DM 查询
AT^IMSPCSCF               ← DM 写 P-CSCF（被 modem 拒绝：+CME ERROR: 50）
```

Modem 上报：

```
^IMSSRVSTATUS: 0,0,2,0,0,0,0,0     ← IMS 服务状态（第 3 位=2 表示语音服务不可用）
RIL: ImsRegState: ims_state: 0
```

---

## 4. 注册状态如何回到 Android

### 4.1 Modem → RIL → HwIms

```
vendor RIL: RadioHisiImpl / ImsService
  → AT^IMSSRVSTATUS / AT^IMSREG / getImsRegistrationState 的响应
  → ImsRadioIndication.imsSrvStatusInd(...)                    [ImsRadioIndication:1500]
  → ImsServiceSub$ImsServiceSubHandler
      EVENT_GET_IMS_REG_STATE: responseArray -> imsRegisterState
        state == 1 -> "REGISTERED"                            [ImsServiceSubHandler:2118]
      → access$3600 -> ImsServiceSub.setImsRegisterState(int)  [ImsServiceSub:5106]
      → access$300  -> ImsServiceSub.notifyImsState(String)    [ImsServiceSub:3711]
```

`setImsRegisterState` 只是保存字段（`iput p1, field@0x64`），真正对外的是 `notifyImsState`：

- 打印日志 `Notify IMS state is REGISTERED,isVowifi is false`；
- 发广播 `huawei.intent.action.IMS_SERVICE_STATE_CHANGED`（带 `state`/`vowifi_state`/`subId`，
  权限 `com.huawei.ims.permission.GET_IMS_SERVICE_STATE`）；
- 更新 `ImsServiceClassTracker` 的能力回调。

### 4.2 HwIms → AOSP framework

HwIms 实现的是 `android.telephony.ims.ImsService`（MMTEL），AOSP 的 `ImsResolver` 绑定它后：

```
HwImsService (MMTEL feature)
  → ImsRegistrationImplBase.onRegistered / onUnregistered
  → framework ImsPhoneCallTracker
  → Phone.isImsRegistered = true/false
```

所以我们在 logcat 看到的 `HwImsServiceImpl[0]: Notify IMS state is REGISTERED` 和
`Phone: isImsRegistered =true` 是这条链的两端。

### 4.3 两个“空实现”（重要）

反编译确认，下面两个看起来像“注册入口”的方法都是空壳：

| 方法 | 位置 | 实现 |
|---|---|---|
| `HwImsService.enableIms(I)` | HwImsService:197 | `return-void` |
| `HwImsService.disableIms(I)` | HwImsService:189 | `return-void` |
| `ImsRIL.sendImsRegistrationState(I, Message)` | ImsRIL:11871 | `logUnimplemented()` |

**EMUI 没有通过 AP 主动触发注册的 API。**

---

## 5. 与 GSI 的对照

| 环节 | EMUI | 我们的 GSI | 状态 |
|---|---|---|---|
| ImsService 绑定 | `config_ims_mmtel_package=com.huawei.ims`（overlay） | 同一 overlay，已启用 | ✅ |
| 用户 VoLTE 开关 | `hw_volte_user_switch[_0/_1]` | 已设置 =1 | ✅ |
| IMS 开关 | radio on → getModemImsSwitch → setImsSwitch → `AT^IMSSWITCH=1` | v17/手动均发送，modem 返回 `<OK` | ✅ |
| IMS 域 | `AT^IMSDOMAINCFG=1` | 已发送 | ✅ |
| 语音域 | `AT+CEVDP=3` | modem 当前就是 3 | ✅ |
| DM/OMA-DM | `ro.config.hw_support_omadm=true` + DM 广播 | Magisk 模块已设 true，DM 查询可用 | ✅ |
| **DM 写 P-CSCF** | `AT^IMSPCSCF` | modem 一律 `+CME ERROR: 50`（facility not subscribed） | ❌ |
| **IMS PDN / P-CSCF** | modem 自建 cid，PCO 取 P-CSCF | cid 1 无 P-CSCF（discovery=0）；cid 9 `VOICE_REGISTRATION_FAIL` | ❌ |
| **SIP REGISTER** | modem 内部完成 | 没有 P-CSCF，modem 不发起 | ❌ |

### 关键差异

EMUI 的 modem 能注册，是因为它拿到了 P-CSCF（PCO 或 DM）。我们的 GSI：

1. **Android 的 IMS PDN（cid 1）**由 DcTracker 建立，P-CSCF discovery=0，网络不会下发 P-CSCF；
2. **modem 自己的 IMS PDN（cid 9）** discovery=1，但建立失败（`VOICE_REGISTRATION_FAIL`）；
3. **DM 写 P-CSCF** 被 modem 以 CME 50 拒绝。

因此 modem 的 IMS 栈永远拿不到 P-CSCF → 不发起 SIP REGISTER → `ims_state: 0`。

---

## 6. 最终判断

**EMUI 的 IMS 注册不是一段 AP 代码，而是“modem 内部 SIP + AP 配置/观测”。**
EMUI 相比 GSI 多出来的不是某个注册函数，而是 **modem 侧的运营商配置**（能让 cid 9 成功建立并拿到
P-CSCF）。GSI 能复刻 AP 侧全部调用（已复刻），但无法让 modem 接受 DM 写入或让网络给 cid 1 下发
P-CSCF——这就是 17:04 偶然成功、之后无法稳定复现的根本原因。
