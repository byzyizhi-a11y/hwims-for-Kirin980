# 逆向与调试记录：Mate 20 Pro GSI 上的 IMS / 来电 / 短信

本文档记录对华为 HwIms（`com.huawei.ims`，EMUI 9.1，ANE 9.1.0.401）在 Android 13 GSI 上的逆向分析、
smali patch、实验与失败原因。供复现与继续研究使用。

---

## 1. 环境

| 项 | 值 |
|---|---|
| 设备 | Huawei Mate 20 Pro UD（LYA-AL10，Kirin 980） |
| 系统 | PixelOS 13 GSI（`treble_arm64_bN-userdebug`），vendor EMUI 9.1 / VNDK 28 |
| root | Magisk 31.1（patched recovery_ramdisk，重启必须 `adb reboot recovery`） |
| 目标 APK | `/system/priv-app/HwIms/HwIms.apk`（`com.huawei.ims`） |
| 工具 | apktool 3.0.3、uber-apk-signer、testkey keystore、adb（userdebug 开 Rooted debugging） |
| framework 参考 | `pixelos-check/fw3-smali`、`fw4-smali`、`tel-smali`（由 GSI 框架反编译） |

设备侧关键路径：

- HwIms：`/data/adb/modules/hwims_system/system/priv-app/HwIms/HwIms.apk`（Magisk 覆盖）
- ImsFix：`com.dsh.imsfix`（`CarrierConfigManager.overrideConfig`）
- ImsCall：`com.dsh.imscall`（托管 PhoneAccount + ConnectionService）

---

## 2. HwIms 类结构（与本项目相关的部分）

| 类 | 作用 |
|---|---|
| `HwImsService` | `ImsService` 入口；`onCreate` 创建 `HwImsServiceImpl`，调用 `ImsSmsConfigHelper.start()` |
| `HwImsServiceImpl` | 核心服务：注册 IMS 回调（call state / MtStatus / ring 等）、`sendImsSmsConfig`、`handleCalls`、`handleMMTELCalls` |
| `HwImsServiceImpl$HwImsServiceImplHandler` | 处理 RIL 消息（`what=7` 对应 `handleCalls`） |
| `ImsRIL` | 对 `vendor.huawei.hardware.radio.ims@1.0::IRadioIms` 的封装（服务实例名 `rildi`/`rildi2`/`rildi3`），含 `getCurrentCalls`、`sendImsGsmSms`、`setImsSmsConfig` 等 |
| `ImsRadioIndication` | IRadioIms 指示回调：`imsCallStateChanged`、`imsCallRing`、`imsCallMtStatusInd`… |
| `ImsServiceCallTracker` | 管理 `mCallList`，`handleCalls(ArrayList)`，`sendIncomingCallIntent`（本项目在此加来电广播） |
| `MtStatusManager` | MT（来电）状态机：`notifyRingCall`、`addIncomingCall`、`setIsBusy` |
| `HwMMTelFeature` | 实现 framework `MmTelFeature`；`getSmsImplementation` 返回 `HwImsSmsImpl` |
| `HwMMTelFeature$CapabilitiesStatusListener` | 能力上报回调（本项目此处强制加 Voice/SMS 能力） |
| `HwMMTelFeature$InCallListener` | `notifyIncomingCall` 转发 session 给 framework |
| `HwImsSmsImpl` | 继承 `ImsSmsImplBase`，只实现了 `sendSms`（调用 `RIL.sendImsGsmSms`） |
| `HwImsSmsHandler` | `sendSms` 的回调分发（`onSendSmsResultSuccess/Error`） |

ROM 常量（framework 参考，Android 13）：

- `RIL_REQUEST_HW_CGSMS_MESSAGE = 0x228`
- IMS 3011 = `UNSOL_HW_IMS_RESPONSE_CALL_STATE_CHANGED`
- IMS 3013 = `UNSOL_HW_IMS_RINGBACK_TONE`
- IMS 3019 = `UNSOL_HW_IMS_VOICE_BAND_INFO`
- 3036 = `UNSOL_HW_IMS_MT_STATUS_REPORT`
- `IRadioIms.setImsSmsConfig(serial, enable)` HIDL transact 码 `0x32`，对应 `AT^IMSSMSCFG=...`
- `ImsSmsImplBase` 接收入口：`onSmsReceived(I, String, [B)` —— **HwIms 未实现**

---

## 3. 开机/注册链路

IMS 注册由 **modem 内部 SIP 栈**完成，AP 侧仅做配置与状态读取。详见
[IMS_REGISTRATION.md](IMS_REGISTRATION.md)（含 AT 交互、P-CSCF 获取问题等）。

HwIms 在开机后做：

1. `HwImsServiceImpl` 构造：`registerForCallStateChanged(handler, what, null)`、`registerForMtStatusReport(...)`、`registerForRing(...)` 等；
2. `HwImsService.onCreate` 启动 `ImsSmsConfigHelper`；
3. ImsFix 在开机后通过 `CarrierConfigManager.overrideConfig` 设置：
   - `carrier_volte_available_bool = true`
   - `carrier_volte_provisioned_bool = true`
   - `config_ims_mmtel_package_override_string = com.huawei.ims`
   （非持久化，需要开机后重新应用；Module 的 `service.sh` 会触发 `com.dsh.imsfix/.BootReceiver`。）

framework 侧判定：

- `Phone.isImsRegistered=true`（日志 `Phone: isImsRegistered =true`）
- `ImsSmsDispatcher: isAvailable: up=true, reg=true, cap=?`（`cap` 由 HwMMTelFeature 能力决定）

---

## 4. 关键机制与原始日志证据

### 4.1 来电（MT）全链路（第一通，正常）

```
rild: radio::imsCallMtStatusInd 0
rild: radio::imsCallRingInd 0
AT:   ^CCALLSTATE: 1,5,1
HwIms: RILJ_IMS[0]: [UNSL]< UNSOL_HW_IMS_MT_STATUS_REPORT 3036
HwIms: RILJ_IMS[0]: [UNSL]< UNSOL_HW_IMS_RESPONSE_CALL_STATE_CHANGED 3011
       → getCurrentCalls → HW_IMS_GET_CURRENT_CALLS [id=1,INCOMING,...]
       → ImsServiceCallTracker: MT Call creating a new call session
       → ImsServiceCallTracker: sendIncomingCallIntent
       → (广播 com.dsh.ims.INCOMING，带 session binder)
ImsCall: onReceive → addNewIncomingCall ok
Telecom: state=RINGING → InCallController 绑定 Dialer
```

### 4.2 通话状态与 3011（拨出场景）

- modem 正常上报：`^CCALLSTATE: 1,0（dial）→1（dialing）→2（alert）→3（active）`
- 但 framework 的 `ImsPhoneConnection` 没有更新：`dumpsys telecom` 一直 `state=DIALING`
- 日志显示 `imsCallStateChanged` 被 HwIms 收到，但**没有**后续 `getCurrentCalls`（`RILJ_IMS[0]: getCurrentCalls,call` 缺失）
- 结论：HwIms 的 3011 处理只对第一次请求有效；需要每次 3011 主动拉取

**修复（v49）**：`ImsRadioIndication.imsCallStateChanged` 末尾无条件请求一次
`getCurrentCalls`（消息 `what=7` 给 `HwImsServiceImpl.sHandler`）。修复后：

```
dumpsys telecom → state=ACTIVE
ImsPhoneCall: maybeChangeRingbackState: state=ACTIVE
InCallController: updateCall ... state=ACTIVE
```

### 4.3 能力上报（决定 IMS 拨号与 SMS 路由）

原实现中 `HwMMTelFeature$CapabilitiesStatusListener.notifyCapabilitiesStatusChanged` 直接转发
framework 的 `MmTelCapabilities`。HwIms 在 GSI 上上报的能力不完整（Voice/SMS 为 false），导致：

- Voice=false ⇒ 框架选择 **CS 拨号（`AT+ATD`）**，中国移动 LTE-only 网络立刻挂断 →
  界面短促“call end”，或卡在 calling；
- SMS=false ⇒ 框架仍因 `isIms() == true` 走 IMS SMS，但 `mUsesImsServiceForIms=false`
  ⇒ 走框架 RIL `IMS_SEND_SMS`，rild 报 **`sendImsSms: Invalid radio tech IMS_SEND_SMS`** → 发送失败。

补丁（强制加能力）：

```smali
.method public final notifyCapabilitiesStatusChanged(Landroid/telephony/ims/feature/MmTelFeature$MmTelCapabilities;)V
    .locals 2
    .param p1, "c"
    if-eqz p1, :skip
    const/16 v1, 0x9          # 0x9 = Voice|SMS；0x1 = Voice only
    invoke-virtual {p1, v1}, Landroid/telephony/ims/feature/MmTelFeature$MmTelCapabilities;->addCapabilities(I)V
    :skip
    iget-object v0, p0, ...CapabilitiesStatusListener;->this$0:L...HwMMTelFeature;
    invoke-virtual {v0, p1}, ...HwMMTelFeature;->notifyCapabilitiesStatusChanged(...)V
    return-void
.end method
```

实测结论：

| 能力 | 拨号 | SMS 发送 | SMS 接收 |
|---|---|---|---|
| 0x9 (Voice+SMS) | IMS ✅ | `ImsSmsDispatcher` → HwIms.`sendSms`（仍失败） | ❌ |
| 0x1 (Voice) | IMS ✅ | 框架 `IMS_SEND_SMS` → rild 拒绝 ❌ | ❌（网络仍走 SMSoIP） |

### 4.4 SMS 路径分析

```
framework: CdmaSMSDispatcher.sendSms( isIms()=true )
  → ImsSmsDispatcher.sendSms  (isAvailable: up=true, reg=true, cap=?)
  → ImsManager.sendSms → IImsMmTelFeature.sendSms
  → HwMMTelFeature.getSmsImplementation() → HwImsSmsImpl.sendSms(...)
       原实现: PhoneFactory.getPhone(slot).mCi → 框架 RIL.sendImsGsmSms(hexPdu)
               → rild: sendImsSms: Invalid radio tech IMS_SEND_SMS ❌
```

尝试的改道（v53–v58）：让 `HwImsSmsImpl.sendSms` 直接调用 HwIms 自己的
`ImsRIL.sendImsGsmSms()`。但：

- v53：`cap` 仍为 false（Voice-only），框架没走 ImsService；
- v54：`cap=true`，确认进入 `HwImsSmsImpl.sendSms`（日志 `sendSms enter`）；
- v55–v58：尝试用 `HwImsServiceImpl.sImsRil` / `sInstance` 取 ImsRIL，**运行时为 null**
  （构造/super 时机、静态放置均验证过，仍取不到）→ 请求没发出，无 `AT^IMSSMSCFG` / 无发送。
- 同时验证：`AT^IMSSMSCFG=0,0,0,0` 可下发（强制关闭 IMS SMS），但网络仍按 IMS 路由：
  来电/收发短信都没有 `+CMT` 进入 modem。

**结论**：短信要可用，需要在 HwIms 中实现 `ImsSmsImplBase.onSmsReceived`（接收），并把发送走通
vendor IMS 通道（不是框架 RIL 的 `IMS_SEND_SMS`）。当前版本未完成。

### 4.5 第二通来电（当前最大未解问题）

两通来电日志对比（v49/v64；`HwImsMMTEL1/2` 与 `HwImsHandlerMsg` 为实验版加的调试日志）：

第一通（13:02:11）：

```
HwImsHandlerMsg: 7
→ HwImsServiceImpl.handleCalls(AsyncResult)
→ HwImsMMTEL1: 1, HwImsMMTEL2: 0
→ ImsServiceCallTracker.handleCalls(list) → sendIncomingCallIntent
```

第二通（13:02:30）：

```
rild: imsCallMtStatusInd / imsCallRingInd / ^CCALLSTATE:1,5,1
RILJ_IMS[0]: getCurrentCalls,call (3011 后)
→ < HW_IMS_GET_CURRENT_CALLS [id=1,INCOMING,...]   (13:02:30)
但 13:02:35 的轮询响应为空，且 handler 再没有 at what=7
```

实验结论：

1. rild/modem 正常上报与响应；
2. 第二通时我们主动 `getCurrentCalls` 的响应**没有被投递到服务 handler**（`HwImsHandlerMsg` 缺失）；
3. 因此 `handleCalls`/tracker 没被调用，`sendIncomingCallIntent` 只有一次；
4. `MtStatusManager.isNeedNotifyImsCallStarted` 恒为 true，不是状态门控；
5. 清理 `TERMINATED` 会话（`purgeTerminatedCalls`）无效——tracker 根本没被调用；

**定位**：HwIms `ImsRIL.getCurrentCalls` 的 **请求/响应串行匹配** 只在首次请求时工作，
后续请求的响应被丢弃/串号；或被 `ImsRIL` 内部 `mRequestList` 回收流程吃掉。

**当前权宜方案**：`watch.sh` 在来电结束后 `killall com.android.phone`，重启后 HwIms 回到
“首次”状态，下一通来电可响。代价是 20–30 秒断网与重新注册。

### 4.6 来电 helper（ImsCall）

- 托管 PhoneAccount（capabilities `VOICE|CALL_PROVIDER` = 0x3），`enablePhoneAccount` 需要
  `MODIFY_PHONE_STATE`；
- 接收 `com.dsh.ims.INCOMING` 广播（必须显式包名 + `FLAG_RECEIVER_INCLUDE_BACKGROUND`），
  从 `Bundle` 取 `session` binder（`putBinder`）；
- `Connection` 状态机：
  - `onAnswer` → `IImsCallSession.accept(0, ImsStreamMediaProfile)`
  - `onDisconnect` → `terminate(0)` + `setDisconnected(LOCAL)` + 清空 `sSession/sNumber`
  - `onReject` → `reject(0)` + `setDisconnected(REJECTED)` + 清空
  - 轮询 `getState()`，只认 `TERMINATED(0x8)` 为对方挂断，`setDisconnected(REMOTE)`；
  - 新来电前先 `forceDisconnect` 旧连接，避免残留通话阻塞拨号；
- `sConn` 静态字段必须存在（曾经漏加导致 `NoSuchFieldError` 崩溃）。

---

## 5. 本项目用到的 smali patch 清单（v49/v2.2 基线）

1. `HwMMTelFeature$CapabilitiesStatusListener.notifyCapabilitiesStatusChanged`：
   强制 `addCapabilities(0x9)`。
2. `HwImsServiceImpl`：新增 `public static sHandler:Landroid/os/Handler;`，在字段 `mHandler`
   赋值后 `sput-object`。
3. `ImsRadioIndication.imsCallStateChanged`：末尾补 `getCurrentCalls`（`what=7`），见 4.2 代码。
4. `ImsServiceCallTracker.sendIncomingCallIntent`：发 `com.dsh.ims.INCOMING`
   广播并携带 session binder；具体为 `new-instance Intent`、`setPackage("com.dsh.imscall")`、
   `addFlags(0x01000000)`、`Bundle.putString/putInt/putBinder`、`sendBroadcast`。
5. （调试版）`HwImsServiceImpl.handleMMTELCalls`、`ImsServiceCallTracker.handleCalls` 等加 Rlog 日志，
   便于定位。
6. （未用于最终版）`HwImsServiceImpl.sInstance` / `sImsRil`、`HwImsSmsImpl.sendSms` 改道等实验，
   因运行时取不到实例而失败。

---

## 6. 失败记录与经验（踩坑目录）

### 6.1 smali / 验证器

| 错误 | 原因 | 修复 |
|---|---|---|
| `VerifyError ... register v1 has type Imprecise Constant: 32767 but expected Reference` | 在构造函数里复用参数寄存器导致类型冲突 | 用空闲寄存器或在方法末尾插入 |
| `VerifyError ... Uninitialized This ... expected Reference ... PC: 0` | 在 `invoke-direct {p0}, <super>` 之前 `sput-object p0` | 放到 super 调用之后 |
| `VerifyError ... encountered data table in instruction stream` | 删代码块时切坏了 switch 数据表/标签 | 用精确行区间替换，不留悬空标签 |
| `Invalid register: v16. Must be between v0 and v15` | 方法 `.locals 15` 时 `invoke-virtual {p1}`（p1=v16） | 先 `move-object/from16 vX, p1` 或用 `/range` |
| `.end method.end method` / `extraneous input '.end method' expecting EOF` | 替换方法体时把原 `.end method` 重复保留 | 去重（行内/尾部） |
| `IllegalAccessError: Field ... is inaccessible` | 跨类读 `private` 字段（如 `mCallList`） | 在所属类加 public accessor |
| `NoSuchFieldError: sConn` | 字段声明没加（条件判断被引用误导） | 显式字段 |
| `NoSuchMethodError setAddress(Landroid/net/Uri;)V` | A13 已移除一参 `setAddress` | 用 `setAddress(Uri, 1)` |
| `NoSuchMethodError Intent.putExtra(String, IBinder)` | 无此重载 | `Bundle.putBinder` + `putExtras` |

### 6.2 运行时 / 逻辑

| 现象 | 原因 |
|---|---|
| 来电不响（helper 崩溃） | `sConn` 字段缺失 → `NoSuchFieldError`，ConnectionService 进程死亡 |
| 拨号卡 calling（v18/v36/v38） | 轮询在拨号期间把空列表喂给 `handleCalls`，打断拨号会话 |
| 第二通即使加轮询也无效（v42/v43） | 轮询响应到达时 modem 列表已空（时间窗错过）或响应未投递 handler |
| `ClassCastException: android.util.Pair cannot be cast to java.util.ArrayList`（v44/v46） | 3011 触发的 `AsyncResult.result` 不总是 ArrayList（有 Pair） |
| `ImsServiceCallTracker` 残留轮询/过滤代码 | 回退版本时未清理干净 → 崩溃；必须按 diff 清理 |
| phone 崩溃循环 `Cannot update that URL: content://telephony/siminfo/-1` | GSI/EMUI 订阅错配（非本项目）；删 siminfo 行会让 SIM ABSENT 且难恢复 |
| `ADB Root access is disabled by system setting` | 恢复出厂后关闭；需在开发者选项打开 Rooted debugging |
| `rild: ... mRadioIndication == NULL` | rild 侧回调未注册（重启 rild/phone 有时出现）；重启 phone 或整机后恢复 |
| HwIms 日志看不到 | `HwImsServiceImpl` 的 `DBG=false`，`log()` 被抑制；需用 `Rlog.d` 直接打或改 DBG |

---

## 7. 诊断命令与日志签名

```bash
# 号码/注册/通话状态
adb shell 'logcat -b radio -d | grep -E "isImsRegistered|HW_IMS_DIAL|AT\+ATD|CCALLSTATE|IMSSMSCFG"'
adb shell 'logcat -d | grep -iE "ImsSmsDispatcher|HwIms|sendIncomingCallIntent|addNewIncomingCall"'
adb shell 'dumpsys telecom | grep -E "state="'
adb shell 'dumpsys carrier_config | grep -iE "carrier_volte|mmtel_package_override"'
adb shell 'dumpsys telephony.registry | grep -m2 mCallState'
adb shell 'cat /data/local/tmp/hwims_watch.log'
```

| 关键字 | 含义 |
|---|---|
| `HW_IMS_DIAL` + `< OK` | IMS 拨号成功到 modem |
| `AT+ATD` | 走 CS 拨号（VoLTE 未启用/未注册） |
| `sendIncomingCallIntent` | HwIms 创建来电会话并广播 |
| `addNewIncomingCall ok` | helper 成功提交来电给 Telecom |
| `RILC: sendImsSms: Invalid radio tech IMS_SEND_SMS` | 框架 RIL 发送 IMS SMS 被 rild 拒绝 |
| `ImsSmsDispatcher isAvailable: ... cap=false` | SMS 能力未上报 |
| `HwImsHandlerMsg: 7` | handler 收到 handleCalls 响应（实验版） |
| `Cannot update that URL: content://telephony/siminfo/-1` | GSI siminfo 崩溃 |

---

## 8. 实验版本索引（HwIms）

（按时间顺序，完整 APK 在工作区 `hwims-build/`）

| 版本 | 改动摘要 | 结果 |
|---|---|---|
| v17 | 开机 `AT^IMSSWITCH=1` | IMS 注册 |
| v18 | poller + SMS 配置 | 破坏 VoLTE |
| v19 | `getSmsImplementation` + `ImsSmsImplBase` 桥接 | SMS 能力引入 |
| v20 | 修卡 DIALING | 基线可用（后为模块 v1.2） |
| v21 | 能力补丁（Voice/SMS） | 影响其它路径 |
| v22 | 构造 init 加 SMS 能力 | VerifyError 修复后仍不稳定 |
| v23 | v20 + 能力补丁 | 拨出 IMS + UI 正常 |
| v24 | 缓存 `HwMMTelFeature` | 拨出卡 DIALING，回退 |
| v25 | 多 subId 通知 | 弃用 |
| v26–v29 | 来电广播 + session binder | 第一通来电响 |
| v30–v40 | 轮询/线程尝试 | 多半无效/崩溃 |
| v41 | v20 + 广播 + ring hook | 第一通稳定，拨出需能力 |
| v42–v45 | 空闲轮询 / 过滤 `/0x7e02` | Phone 崩溃（IllegalAccess / ClassCast） |
| v46 | v41 + 能力 | 拨号恢复；残留过滤导致 ClassCast |
| v47 | 清理轮询，但 handler 损坏 | VerifyError |
| v48 | v19 handler 还原 | 拨号仍 CS（缺能力） |
| v49 | v20 + 能力 + 3011 轮询 | 拨出 ACTIVE ✅，第一通来电 ✅（最终基线） |
| v50–v52 | Voice-only / 强制 `IMSSMSCFG=0` | 短信发送走 RIL 被拒 / 收不到 |
| v53–v58 | HwImsSmsImpl 改走 ImsRIL / `sInstance` | 运行时 null，未发出 |
| v59–v64 | 清理 TERMINATED、`handleCalls`/handler 日志 | 第二通问题定位（响应未投递），未修 |
| v2.2 模块 | v49 + helper + ImsFix + `watch.sh` | 自动重启方案 |

---

## 9. 复现/构建

```bash
# 反编译（源在 hwims-build/hisi/HwIms-ANE-9.1.0.401）
java -jar tools/apktool.jar d HwIms.apk -o hwims-build/hisi/HwIms-ANE-9.1.0.401

# 构建（注意 tmp 目录存在）
mkdir -p hwims-build/tmp
java -Djava.io.tmpdir=hwims-build/tmp -jar tools/apktool.jar b \
  hwims-build/hisi/HwIms-ANE-9.1.0.401 -o hwims-build/HwIms-v99-unsigned.apk

# 签名
java -Djava.io.tmpdir=hwims-build/tmp -jar tools/uber-apk-signer.jar \
  --apks hwims-build/HwIms-v99.apk --ks hwims-build/key.jks \
  --ksAlias testkey --ksPass testkey --ksKeyPass testkey --allowResign --overwrite --skipZipAlign
```

安装（模块内覆盖）：

```bash
adb root
adb push HwIms-v99.apk /data/local/tmp/
adb shell "cp -f /data/local/tmp/HwIms-v99.apk /data/adb/modules/hwims_system/system/priv-app/HwIms/HwIms.apk"
adb reboot recovery
```

---

## 10. 待解问题

1. **第二通来电**：`ImsRIL.getCurrentCalls` 后续请求响应不进 handler（串行/匹配逻辑）；
   需读 `ImsRIL` 的 request/response 与 `mRequestList` 管理代码。
2. **SMS**：
   - 接收：实现 `ImsSmsImplBase.onSmsReceived`，找到 vendor IMS → PDU 的通道
     （当前 `IRadioIms` 1.0 没有 SMS indication，可能需 vendor 私有接口或 modem 直通）；
   - 发送：绕开框架 RIL 的 `IMS_SEND_SMS`（rild 拒绝），走 HwIms ImsRIL 的 HIDL 请求。
3. **稳定性**：`watch.sh` 的 phone 重启权宜方案导致网络 20–30 秒中断；长期方案仍是修 HwIms。

---

*最后更新：2026-12-19*
