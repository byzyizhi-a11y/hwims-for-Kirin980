# hwims-for-Kirin980
Mate 20 Pro (LYA-AL10) + PixelOS 13 GSI：VoLTE / IMS 逆向与修复记录
本项目记录了在华为 Mate 20 Pro UD（LYA-AL10，Kirin 980，EMUI 9.1 vendor / VNDK 28）上刷入
PixelOS 13 GSI（`treble\_arm64\_bN-userdebug`） 后，让 VoLTE 通话、来电、短信 尽量可用的
完整过程：动手前的事实梳理、APK 逆向、smali patch、失败尝试与原因记录，以及最终的 Magisk 模块。
> ⚠️ 本项目仅用于个人设备研究与学习。HwIms（`com.huawei.ims`）是华为专有软件，
> \*\*请勿在 GitHub 上分发 HwIms.apk / ImsFix.apk 等专有二进制\*\*。建议只发布脚本、smali patch、
> 模块框架与文档，由使用者从自己的 EMUI 固件中提取 APK 后本地构建。
---
1. 当前状态（实测）
功能	状态	说明
VoLTE 注册	可用	modem 驱动，`isImsRegistered=true`
拨出电话	可用	IMS 拨号（`HW\_IMS\_DIAL`），UI 正常显示 ACTIVE/计时/挂断
第一通来电	可用	响铃 + 来电界面 + 接听/挂断
第二通及之后的来电	需修改 	自动重置方案：每通来电结束后重启 `com.android.phone`，使下一通恢复为“第一通”
短信（发送）	不可用 	框架强制走 IMS SMS 路径，HwIms 的发送实现依赖框架 RIL 的 `IMS\_SEND\_SMS`，被 rild 拒绝（`Invalid radio tech`）
短信（接收）	不可用 	HwIms 未实现 `ImsSmsImplBase.onSmsReceived`，无法接收 IMS 短信（GSI 上网络仍走 SMSoIP）
稳定性	需注意 	自动重启 phone 会造成 20–30 秒无网络/IMS 重新注册
---
2. 模块（Magisk）
最终模块：`magisk-hwims-v2.2.zip`（工作区根目录）
```
magisk-hwims/
├── module.prop              # 模块信息
├── customize.sh             # 安装时写入 /data/adb/service.d/hwims\_watch.sh
├── post-fs-data.sh          # resetprop ro.config.hw\_support\_omadm true
├── service.sh               # overlay 启用、ImsFix/ImsCall 授权、启动 watch.sh
├── watch.sh                 # 来电结束后自动重启 phone 进程
├── sepolicy.rule            # allow rild config\_prop ...
├── system/priv-app/
│   ├── HwIms/HwIms.apk      # 修复版 HwIms（来源：EMUI 固件，本地构建）
│   ├── ImsCall/ImsCall.apk  # 来电 helper（自行编写）
│   └── ImsFix/ImsFix.apk    # carrier config 覆盖（自行编写）
```
安装
```bash
adb push magisk-hwims-v2.2.zip /data/local/tmp/
adb shell su -c 'magisk --install-module /data/local/tmp/magisk-hwims-v2.2.zip'
adb reboot recovery        # 本机必须用 reboot recovery（否则会进 eRecovery）
```
安装后确认：
```bash
adb shell su -c 'ls /data/adb/service.d/hwims\_watch.sh'
adb shell 'cat /data/local/tmp/hwims\_watch.log'   # service.d start / watch start
adb shell 'dumpsys telephony.registry | grep -m1 mCallState'
```
行为说明
每次来电结束后约 2 秒，`watch.sh` 执行 `killall com.android.phone`；
phone 进程自动重启，网络/IMS 约 20–30 秒后恢复；
恢复后下一次来电会被 HwIms 当作“第一通”正常处理。
---
3. 架构与原理速览
```
modem（Balong）内部 IMS/SIP 协议栈
   │  HIDL vendor.huawei.hardware.radio.ims@1.0 (实例 rildi/rildi2/rildi3)
   ▼
HwIms（com.huawei.ims，运行于 com.android.phone 进程）
   │  IRadioIms 指示 + getCurrentCalls 拉取
   ▼
Android 13 framework（ImsPhoneCallTracker / MmTelFeature）
   ▼
Telecom → Google Dialer（通话 UI）

来电补充路径：
HwIms ImsServiceCallTracker.sendIncomingCallIntent
   → 广播 com.dsh.ims.INCOMING（带 IImsCallSession binder）
   → ImsCall helper（com.dsh.imscall）
   → TelecomManager.addNewIncomingCall()
   → 系统来电界面
```
关键组件：
组件	包名/路径	作用
HwIms	`com.huawei.ims`	EMUI 的 ImsService，处理 MMTEL 通话、SMS、VT
ImsFix	`com.dsh.imsfix`	用 `CarrierConfigManager.overrideConfig` 打开 VoLTE 可用/已开通、指定 IMS 包名
ImsCall	`com.dsh.imscall`	托管 PhoneAccount + ConnectionService；接听/拒接/挂断转发到 IMS session
watch.sh	`/data/adb/service.d/hwims\_watch.sh`	来电结束后重启 phone 进程（绕过第二通来电 bug）
更详细的机制分析见：
docs/REVERSE_ENGINEERING.md —— 本轮逆向的全部技术细节与失败记录
docs/IMS_REGISTRATION.md —— EMUI IMS 注册机制（modem 内部 SIP、AP 只是配置与观测）
---
4. 关键根因与修复一览
4.1 拨号/通话 UI 卡在“正在呼叫”（DIALING/DISPLAYING 不更新）
现象：能拨号，甚至对方已接通，但界面一直卡在“正在呼叫”。
根因：HwIms 收到 modem 的 3011（`UNSOL\_HW\_IMS\_RESPONSE\_CALL\_STATE\_CHANGED`）后，
不会每次都请求 `getCurrentCalls`；框架的 `ImsPhoneConnection` 得不到状态更新。
修复（HwIms smali，最小改动）：在 `ImsRadioIndication.imsCallStateChanged` 末尾补一次请求：
```smali
sget-object v0, Lcom/huawei/ims/HwImsServiceImpl;->sHandler:Landroid/os/Handler;
if-eqz v0, :skip
const/4 v1, 0x7
invoke-virtual {v0, v1}, Landroid/os/Handler;->obtainMessage(I)Landroid/os/Message;
move-result-object v1
iget-object v2, p0, Lcom/huawei/ims/ImsRadioIndication;->mRil:Lcom/huawei/ims/ImsRIL;
if-eqz v2, :skip
invoke-virtual {v2, v1}, Lcom/huawei/ims/ImsRIL;->getCurrentCalls(Landroid/os/Message;)V
:skip
```
`HwImsServiceImpl` 中新增静态 handler 引用（在 `mHandler` 赋值后）：
```smali
.field public static sHandler:Landroid/os/Handler;
...
sput-object v0, Lcom/huawei/ims/HwImsServiceImpl;->sHandler:Landroid/os/Handler;
```
效果：`dumpsys telecom` 出现 `state=ACTIVE`，界面与计时正常。
4.2 能力（Capabilities）开关与 SMS 路由
`HwMMTelFeature$CapabilitiesStatusListener.notifyCapabilitiesStatusChanged` 被修改为强制加能力：
值	含义	结果
`0x9`	Voice + SMS	拨号走 IMS（`HW\_IMS\_DIAL`）；SMS 走 `ImsSmsDispatcher` → HwIms `sendSms`
`0x1`	Voice only	拨号仍走 IMS；但框架认为 IMS 已注册，SMS 走框架 RIL `IMS\_SEND\_SMS`，被 rild 拒绝：`sendImsSms: Invalid radio tech IMS\_SEND\_SMS`
结论：只要 IMS 注册，框架强制把 SMS 路由到 IMS；关闭 SMS 能力并不能回退到 CS，反而发不出短信。
4.3 第二通来电不响
已确认的事实链（两通来电日志）：
modem/rild 两通都上报 `imsCallMtStatusInd` / `imsCallRingInd` / `^CCALLSTATE: 1,5,1`；
第一通：`HW\_IMS\_GET\_CURRENT\_CALLS` 返回 `\[id=1,INCOMING...]` → `handleCalls` → `sendIncomingCallIntent` → helper 响铃；
第二通：rild 同样返回 `INCOMING`，但 HwIms 的服务 handler 不再收到有效响应（无 `Message received: what = 7`），不会再次调用 tracker；
多次尝试（v30–v64）：轮询线程、handler 自循环、处理器过滤、清理 TERMINATED 会话、静态实例引用等，均失败或引入崩溃（详见逆向文档的“失败记录”）。
当前方案（v2.2）：`watch.sh` 来电结束后重启 phone 进程，让下一通恢复为“第一通”。
4.4 `siminfo/-1` 崩溃（GSI 侧问题，勿踩坑）
恢复出厂/改动 siminfo 后曾出现：
```
java.lang.UnsupportedOperationException: Cannot update that URL: content://telephony/siminfo/-1
  at TelephonyProvider.update
  at SubscriptionController.setMccMnc
  at GsmCdmaPhone.initRatSpecific
```
是 GSI/EMUI 兼容问题，与我们模块无关。不要删除 `telephony.db` 的 siminfo 行来“修复”——
会导致 SIM ABSENT 且无法自动恢复；正常做法是恢复出厂或重刷。
---
5. 版本历史（HwIms / 模块）
HwIms 版本号对应工作区 `hwims-build/HwIms-vNN.apk`；模块版本对应 `magisk-hwims-vX.Y.zip`。
完整记录见逆向文档，以下是关键节点：
版本	变更	结果
v17	开机自动 `AT^IMSSWITCH=1`	IMS 能注册
v18	poller 尝试 + SMS 配置 helper	破坏 VoLTE，放弃
v19	SMS bridge（`getSmsImplementation` + `ImsSmsImplBase`）	引入 SMS 能力问题
v20	修复卡 DIALING	拨出+UI 正常（后续模块 v1.2 的基线）
v23	v20 + 能力补丁（Voice	SMS）
v26–v29	增加 `com.dsh.ims.INCOMING` 广播（Bundle 携带 session binder）	第一通来电可响
v30–v45	各种轮询/过滤/清理方案	多数引发崩溃或无效，已弃用
v41	v20 基线 + 广播 + ring hook	第一通稳定，拨出因缺能力回退 CS
v46	v41 + 能力补丁	IMS 拨号恢复；但残留过滤代码导致 phone 崩溃（`ClassCastException: Pair`)
v49	v20 + 能力 + 3011 轮询修复（本仓库基线）	拨出 UI ACTIVE 修复，第一通来电可用
v50–v56	能力开关/短信路径试验、`ImsRIL.sendSms` 改道	失败（`sImsRil NULL`，`sInstance` 方案未成功）
v59–v64	清理 TERMINATED 会话、`handleCalls`/列表日志定位	第二通问题定位到响应投递层，未修复
v2.2 模块	v49 + helper + ImsFix + `watch.sh` 自动重置	可用方案
模块 zip 历史：v1.2（v20 基线）→ v1.3.x（helper 修复）→ v1.4/v1.5（v29/v41）→
v1.6（v46）→ v1.7（v49）→ v1.8/v1.9/v2.0（能力/短信试验）→ v2.1（v49）→ v2.2（+自动重置）。
---
6. 工具与构建
```bash
# 反编译
java -jar tools/apktool.jar d HwIms.apk -o hwims-build/hisi/HwIms-ANE-9.1.0.401

# 构建（必须有 tmp 目录）
mkdir -p hwims-build/tmp
java -Djava.io.tmpdir=hwims-build/tmp -jar tools/apktool.jar b \\
  hwims-build/hisi/HwIms-ANE-9.1.0.401 -o HwIms-vNN-unsigned.apk

# 签名（testkey）
java -Djava.io.tmpdir=hwims-build/tmp -jar tools/uber-apk-signer.jar \\
  --apks HwIms-vNN.apk --ks hwims-build/key.jks \\
  --ksAlias testkey --ksPass testkey --ksKeyPass testkey --allowResign --overwrite --skipZipAlign

# 安装到模块（adb root 已开启时）
adb push HwIms-vNN.apk /data/local/tmp/
adb shell "cp -f /data/local/tmp/HwIms-vNN.apk /data/adb/modules/hwims\_system/system/priv-app/HwIms/HwIms.apk"
adb reboot recovery
```
> 说明：本机启动后有时需要 `adb root` 才能写 `/data/adb`；若 `adb root` 报
> “ADB Root access is disabled”，在 设置 → 开发者选项 打开 Rooted debugging。
---
7. 诊断命令
```bash
adb shell 'logcat -b radio -d | grep -E "isImsRegistered|HW\_IMS\_DIAL|CCALLSTATE"'
adb shell 'logcat -d | grep -iE "HwIms|ImsSms|sendIncomingCallIntent|addNewIncomingCall"'
adb shell 'dumpsys telecom | grep -E "state="'
adb shell 'dumpsys carrier\_config | grep -iE "volte|mmtel\_package"'
adb shell 'cat /data/local/tmp/hwims\_watch.log'
```
现象 → 方向：
现象	检查点
拨号立刻 call end	`AT+ATD`（CS）还是 `HW\_IMS\_DIAL`（IMS）；能力/`isImsRegistered`/carrier config
拨号卡 calling	`getCurrentCalls` 是否在 3011 后发生（v49 修复）
来电不响	广播是否发出 / `addNewIncomingCall` 是否成功 / helper 是否在
第二通不响	是否只是 HwIms 状态问题（本项目的已知限制）
phone 崩溃循环	`logcat -d -b crash` 看 `VerifyError`/`IllegalAccessError`/`ClassCastException`/`siminfo/-1`
---
8. 已知限制与后续方向
第二通来电：需要修复 HwIms `ImsRIL.getCurrentCalls` 响应投递（后续请求响应不到 handler）。
可继续的方向：反编译 `ImsRIL` 请求串行/响应匹配逻辑；或改用 framework 侧 ImsService 调用。
短信：需要实现 `ImsSmsImplBase.onSmsReceived` 并从 vendor IMS 通道获取 PDU；
以及让发送走通 IMS（当前框架 `IMS\_SEND\_SMS` 被 rild 拒绝）。
自动重启 phone 会造成 20–30 秒网络中断，属于权宜方案。
不要将本方案用于日常主号以外的重要通信场景；请先备份数据。
---
9. 法律与致谢
HwIms 及其资源版权归 Huawei 所有；本仓库不包含其源码，仅提供研究与互操作说明。
使用了 AOSP 框架（Android 13）公开 API 与 HIDL 接口信息。

