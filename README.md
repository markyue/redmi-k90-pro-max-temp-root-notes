# Redmi K90 Pro Max（myron）HyperOS 4 临时 Root 与 Quick Share 恢复记录

> 2026-12-20 实机尝试记录。脱敏分享，不含序列号、IP、账号、邮箱、截图或个人路径。
>
> 结论：在 **Bootloader 保持锁定、不刷写任何分区** 的前提下，用 `CVE-2026-98260` 临时 Root 成功加载 KernelSU LKM，再用 Zygisk Next + LSPosed + XApps 解除国行 GMS 特性限制，恢复了原生 **Quick Share**。试验结束后已硬重启并清理模块、APK 和临时文件，手机回到未 Root 状态。

## 环境与实机指纹

| 项 | 值 |
|---|---|
| 机型 | Redmi K90 Pro Max，型号 `25102RKBEC`，代号 `myron` |
| 系统 | HyperOS 4.0，`OS4.0.8.0.XPMCNXM` |
| Android | 17（SDK 37） |
| 内核 | `6.12.69-android16-6-g43b5ab7e247d-abogki561813157-4k` |
| 安全补丁 | 2026-10-01 |
| Bootloader | `ro.boot.flash.locked=1` |
| Verified Boot | `ro.boot.verifiedbootstate=green`，`ro.boot.veritymode=enforcing` |
| 区分 | 国行 ROM；初始已安装 GMS/Play 商店/Google 相册等 |
| 试验前权限 | `uid=2000(shell)`，无 `su` |

## 路线总览

```text
CVE-2026-98260（内核 UAF）
  → fake cred（full caps）
  → KernelSU v3.3.1 LKM late-load
  → Zygisk Next + LSPosed
  → XApps 1.0.10
  → XGoogle「移除 GMS 使用限制」
  → soft reboot
  → 原生 Quick Share 可用
```

全程没有解锁 Bootloader、没有写 `boot/init_boot`、没有回锁操作。最终清理前手机仍是 `locked=1 / green / enforcing`。硬重启后临时 Root、LSPosed Hook 和 GMS 解除限制都消失。

## 使用到的上游项目

| 项目 | 版本 / 提交 | 用途 |
|---|---|---|
| [kirito787-neet/k90-temp-root](https://github.com/kirito787-neet/k90-temp-root) | commit `a30740ca5` | K90 Pro Max 的 CVE-2026-98260 适配、profile、运行手册 |
| [KernelSU](https://github.com/tiann/KernelSU/releases/tag/v3.3.1) | v3.3.1 (`32680`) | LKM 模式 Root 管理器；由临时提权后 late-load |
| [Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.5.2) | v1.5.2 (`864-a4a72ce-release`) | Zygisk 实现，供 LSPosed 注入 |
| [LSPosed](https://github.com/LSPosed/LSPosed/releases/tag/v2.2.2) | v2.2.2 (`7954`) | Xposed 框架，API 102 |
| [XApps](https://github.com/Leekin2/XApps/releases/tag/1.0.10) | 1.0.10 (`151`) | 原 XGoogle，用于国行 HyperOS 4 的 GMS 限制解除 |
| [CVE-2026-98260](https://nvd.nist.gov/vuln/detail/CVE-2026-98260) | 2026-10-06 | `exec()` / POSIX CPU timer 的本地提权 UAF，CVSS 7.8 High |

使用的原始 `poc/cve-2026-98260/timer/timer_myron` 校验值：

```text
7efc3f98066368dd98b83c94bbe08879256eaba7726e33ccc9d5da086d2d0c45  timer_myron
约 297 KB 的静态 ELF，aarch64
```

## 1. 执行临时 Root

### 1.1 准备

- 打开开发者选项和 USB 调试，电脑已获 ADB 授权。
- 电量建议至少 40%，并保持充电。
- 关闭自动 OTA，试验期间不要重启、关机或升级。
- 只从上游 release/仓库取二进制；不要把来源不明的 `ksu`、`ksud` 或预修补 boot 镜像塞进来。

安装 KernelSU 管理器（普通 APK 安装，不要求先有 Root）：

```bash
adb install -r KernelSU_v3.3.1_32680-release.apk
```

推送适配载荷并确认 profile 命中：

```bash
adb push poc/cve-2026-98260/timer/timer_myron /data/local/tmp/timer2
adb shell chmod 755 /data/local/tmp/timer2
adb shell /data/local/tmp/timer2 build
# 应看到 6.12.69-android16-6-g43b5ab7e247d-abogki561813157-4k
# 以及 STATIC_TIMER_SITE、TASK_ALLOC_BYTES=0x1840 等 profile 字段
```

### 1.2 运行

成功这次用原始 `timer_myron`，把整个进程树严格绑到 CPU 2，并在后台运行：

```bash
adb shell 'cd /data/local/tmp && rm -f t.log && \
  setsid taskset 4 ./timer2 fake > t.log 2>&1 </dev/null &'
```

**不要在它运行时频繁 `adb shell` 轮询**，等约 60 秒后再读一次日志：

```bash
adb shell 'tail -60 /data/local/tmp/t.log'
adb shell 'su -c id'
adb shell 'grep "^kernelsu " /proc/modules'
adb shell getenforce
```

成功标志：

```text
[+] cred writes landed, waking child
[child] woke uid=0 euid=0
[ksu] late-load rc=0
KSU_LOADED
[+] done; fake cred page held by this process, reboot to clean

su -c id → uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
/proc/modules → kernelsu ... Live
getenforce → Enforcing
```

### 1.3 踩坑记录（重要）

1. **别把 `taskset f` 当成单核绑定。** `f` 是 0–3 号 CPU 的掩码。成功这次使用 `taskset 4`，只留 CPU 2（载荷日志中的 `cpu=2`、profile 读取的是 CPU 2 的 trace）。
2. **trace 环缓冲大小会出问题。** 某次失败会话中 `per_cpu/cpu2/buffer_size_kb` 只有 `7`（单位 KB），`timer2` 报 `page event ids not found`，凭据和 timer 分配记录会被后台噪声淹没。干净重启后看到的是 `1410`，用上游原始载荷正常跑通。运行前可以先读这个值：

   ```bash
   adb shell cat /sys/kernel/tracing/per_cpu/cpu2/buffer_size_kb
   ```

   我也试过修改 timer 源码（缩小 discovery 的 mmap 长度、在创建 4096 个 timer 期间持续 drain、重算基址）——这些实验版并没有带来最终成功，反而因为重复打开 `trace_pipe_raw`、污染 histogram 导致 `plant1 burst missed`。**最终成功的是上游未改动的 `timer_myron` + 干净重启后的 1410 KB 缓冲。** 不建议照着这些临时补丁复现。
3. **失败后不要 kill 挂起的 `timer2`。** 有一次运行到 `stage fake_cred`，子进程仍为 `uid=2000/euid=2000`，日志出现 `parking without reap (zombie held)`，此时 SELinux 为 Permissive，Root 没有成功。安全处理只有硬重启。硬重启后 SELinux 回到 Enforcing。
4. 成功不是 100% 一次命中。干净启动后的第二次运行才成功；第一次运行虽然能抓齐 4096 条 timer 记录，但最终停在 `child did not reach euid 0`。这种内核漏洞有调度、slab 状态相关的波动。
5. 成功后不要把 `timer2` 杀掉。它是持有 fake cred 页的父进程。我确认其 `oom_score_adj=-1000`，并再次写入确认；只要不断电/硬重启，`ksud soft-reboot` 可以保留 Root，`uptime` 递增是判断软重启成功的依据。

## 2. 安装 Zygisk Next + LSPosed

KernelSU LKM 加载后，用它的 `ksud` 安装模块：

```bash
KSUD=/data/adb/ksu/bin/ksud
adb shell "su -c '$KSUD module install /data/local/tmp/Zygisk-Next-1.5.2-864-a4a72ce-release.zip'"
adb shell "su -c '$KSUD module install /data/local/tmp/LSPosed-v2.2.2-7954-release.zip'"
```

**踩坑：** 运行时用 `ksud module install` 安装后，文件会先落在 `/data/adb/modules_update/`，`/data/adb/modules/` 里只是占位，直接启动 `zygiskd` 会发现二进制不存在。需要触发一次 `post-fs-data` 让 KernelSU 提升 `modules_update`：

```bash
adb shell "su -c 'export ZYGISK_ENABLED=1; \
  (setsid /data/adb/ksu/bin/ksud post-fs-data \
   >/data/local/tmp/postfs.log 2>&1 </dev/null &); echo started'"
sleep 12

# 检查 /data/adb/modules/zygisksu/bin/zygiskd64 已经存在
adb shell "su -c '/data/adb/modules/zygisksu/bin/zygiskd64 start'"
adb shell "su -c 'ps -A -o PID,PPID,NAME | grep -E \"zn-daemon|zn-nsdaemon|lspd\"'"
```

`znctl status` 里看到 `zygote_states:0` 可以继续；`inject_state:1`、`root_status:KernelSU`、`modules64:1,zygisk_lsposed` 是正常信号。随后软重启，让 Zygisk 注入新 zygote：

```bash
adb shell "su -c '/data/adb/ksu/bin/ksud soft-reboot'"
sleep 20
```

软重启后核对：

```bash
adb shell 'su -c id'
adb shell 'cut -d" " -f1 /proc/uptime'   # 必须递增，不是硬重启
adb shell 'ps -A -o PID,PPID,NAME | grep -E "zn-daemon|zn-nsdaemon|lspd"'
adb shell "su -c 'ls /data/adb/lspd/config/modules_config.db'"
```

成功这次看到 `zn-daemon`、`zn-nsdaemon-zygote`、`lspd` 在运行，并且 `modules_config.db` 存在。过程中如果启动了多个 `zn-daemon`，不要困惑于进程名不是 `zygiskd`——`ps` 里显示为 `zn-daemon`；让一个正常运行的实例注入即可。

## 3. 安装 XApps 并解除 GMS 区域限制

XApps 是「XGoogle + XSecurity + XAod + XNotify」合一模块；这里只用了 XGoogle 的「移除 GMS 使用限制」。

```bash
adb shell "su -c '$KSUD module install /data/local/tmp/XApps-1.0.10.zip'"
```

安装输出应看到：

```text
- XApps app: installed
- lsposed: enabled, scope ticked (29 new)
- XGoogle system parts
- No mount module found ...
- Module installed successfully!
```

第一个重要点：**安装时 LSPosed 必须已在运行，且 `/data/adb/lspd/config/modules_config.db` 存在。** 否则 XApps 无法写入 LSPosed 作用域。我们是在 Zygisk/LSPosed 已经软重启验证后，才安装 XApps。

第二个重要点：**安装 XApps 后同样要触发 `post-fs-data` 提升模块，再做一次软重启**，否则 XApps 会显示“未启用，请在 LSPosed 中启用 XApps”。安装时它虽然是先装进 `modules_update`，但 `post-fs-data` 后会自动提升并运行脚本：

```bash
adb shell "su -c 'export ZYGISK_ENABLED=1; \
  (setsid /data/adb/ksu/bin/ksud post-fs-data \
   >/data/local/tmp/postfs3.log 2>&1 </dev/null &); echo started'"
sleep 12
adb shell "su -c '/data/adb/ksu/bin/ksud soft-reboot'"
sleep 20
```

之后打开 XApps（`io.github.leekin2.xapps`），首页应显示 **“已在 LSPosed 中启用”**。进入 **XGoogle → 设置 → 系统 → 移除 GMS 使用限制**，把开关打开（`checked=true`）。再软重启一次使 system_server 重新加载 Hook。

> UI 提示：XGoogle 设置页的功能列表很长，自动化点按要确保目标开关完整露在固定标题栏下方；被裁切到标题栏下面的开关点击可能无效。必要时分多次小步滑动并 dump UI 验证 `checked`。

### 验证 Quick Share

此前（未开启 GMS 解除、XApp 未生效时）执行：

```bash
adb shell am start -W -n com.google.android.gms/.nearby.sharing.unified.UnifiedActivity
```

虽然返回 `Status: ok`，但 Activity 立即结束、前台回到桌面——这就是国行 GMS 地区限制的表现。

启用 XApps 并软重启后，同一个命令成功把 `UnifiedActivity` 留在前台，显示：

```text
设置“快速分享”
选择账号和隐私设置
谁能与您分享内容
您的设备名称将显示为……
继续
```

点“继续”后直接进入 Quick Share 主界面：“正在查找附近的设备…”，底部有“接收 / 发送”。这说明原生 Quick Share 已恢复，**不需要 Hybrid Mount**；Hybrid Mount 是 XApps 其他系统组件（例如完整 systemize Google App 等）在无原生挂载的 KernelSU 上需要的，但 Quick Share 的 GMS 特性 Hook + SystemUI 磁贴 Hook 属于 LSPosed 模块部分。

实现上，XApps 的 `GmsRegionRestrictionHooker` 在 `system_server` 的 `PackageManager` / `SystemConfig` 中隐藏了两个国行特性名：

```text
cn.google.services
com.google.android.feature.services_updater
```

Quick Share 的 GMS 组件在系统中本来就存在（`com.google.android.gms/.nearby.sharing.unified.UnifiedActivity` 等），只是此前被桌面/地区判断挡住。解除后系统提示与设置页即可正常弹出。

## 4. 未完成/未验证的部分

- **Google 登录通行密钥**：XGoogle 的「通行密钥与密码管理器」开关是 `checked=true`，但 Logcat 显示：

  ```text
  XGoogle: Scope check for passkey: missing=[com.xiaomi.scanner] systemMissing=false
  ```

  XApps 界面也显示“作用域不完整 / LSPosed 中未勾选：AI扫描”。也就是说 `com.xiaomi.scanner` 没被加进 LSPosed scope。原因之一是 XApps App 当时没有 KernelSU Root 权限，切换开关无法调用 ScopeWriter；在 KernelSU 中确认 XApps 的“超级用户”已勾上后，需要再把通行密钥开关关/开一次触发补 scope，并软重启。本次清理前没走到验证 Google 登录弹出通行密钥这一步。
- **Google 相册无限备份/Pixel 伪装**：XApps 1.0.10 里有 `photos_unlimited` 功能（仅 Hook Google 相册主进程，将其 Build 字段和 Pixel feature 报告伪装成 2016 Pixel/Pixel XL）；本次没有打开，也没有验证，不应当作已完成项。
- **GMS 自动更新**：测试期间 Google Play 服务从 `26.48.32` 自动更新到 `26.49.34`。Quick Share 的成功验证发生在更新前；更新后未重新做回归测试，模块是否跟随新版 GMS 需要重新验证。
- **Root 隐藏**：本次没有安装 Shamiko/HMA/NoMount/SUSFS；只依靠临时 Root 且 BL 锁定的 TEE 状态。不要据此认为银行 App/游戏一定通过。临时 Root 仍然会被检测 Root 的软件看见。
- **Google One 设备备份**：试验中 `bmgr enable true` 可以暂时让 Google One 备份界面出现并成功运行一次（设备备份约 43 MB）；它与 Root 无关，但重启后又回到 `Backup Manager currently disabled`。需要重新评估非 Root 的持久化方式。

## 5. 回滚 / 清理

临时 Root 是内存状态，**硬重启即可清掉** root、timer2、KernelSU LKM、Zygisk、LSPosed 和所有 GMS Hook。硬重启后验证：

```text
locked=1
vbstate=green
veritymode=enforcing
getenforce=Enforcing
command -v su → 空
/proc/modules 不含 kernelsu
pidof timer2 → 空
```

但要彻底清除安装物，还需要在硬重启前（或重跑临时 Root 后）做：

```bash
# 卸载 App
pm uninstall me.weishu.kernelsu
pm uninstall io.github.leekin2.xapps
pm uninstall com.google.android.syncadapters.calendar  # 由 XApps 安装

# 以当时存活的 root 删除模块、LSPosed 数据库和临时工具
su -c 'rm -rf /data/adb \
  /data/local/tmp/k90-root-kit \
  /data/local/tmp/timer2 /data/local/tmp/timer2_patched \
  /data/local/tmp/t.log /data/local/tmp/t_orig.log /data/local/tmp/t_orig2.log \
  /data/local/tmp/x_window.xml /data/local/tmp/ksu_stage.sh'

adb reboot
```

本次清理后实际状态：

- `uptime`（重启后）已重置，`su`、`kernelsu` LKM、`timer2` 均不存在。
- `/data/adb` 不存在，试验用 APK/模块/日历同步适配器已卸载。
- `/data/local/tmp` 中本次的 timer、日志、工具包已删除。
- `ro.boot.flash.locked=1`、`ro.boot.verifiedbootstate=green`、`ro.boot.veritymode=enforcing`、`getenforce=Enforcing`。

说明：XApps 在运行期间还给若干 Google 应用授予了普通运行时权限；这些权限不会因卸载模块自动撤销，但不会给予 Root，也不属于 BL/系统分区改动。

## 6. 风险与适用边界

- 这是**内存漏洞利用，不是永久 Root**；硬重启、关机、没电、内核 panic 都会丢 Root。对需要每天稳定 Root 的场景不适合。
- 漏洞利用可能 panic、重启或进入 parked 状态；失败后不要 `kill -9`，只硬重启。
- `ksud soft-reboot` 能保留 Root，但属于非正常启动路径；软重启后至少确认 `uptime` 递增、`su` 可用、Zygisk/LSPosed 进程在。
- 只对你自己的设备、匹配的内核构建使用。`timer_myron` 的偏移/profile、内核 build 字符串必须一致；其他 HyperOS 版本即使内核字符串看起来一样，也要自行复核。
- XApps 依赖 GMS/Google App 的具体版本和 Hook 目标；GMS 自动更新可能破坏功能。需要关闭自动更新或每次验证。
- 厂商未来 HyperOS/Google 更新随时可能封堵；这份记录只反映 2026-12-20 的 `OS4.0.8.0.XPMCNXM` 状态，测试会话期间 GMS 从 26.48.32 自动更新到 26.49.34。
- 未解锁 Bootloader、未 TEE 伪造，因此 TEE 认证保持原厂 `green`；但 Root 自身的运行时检测面仍在。

## 参考

- [k90-temp-root：K90 Pro Max 免解锁临时 root 手册与 PoC](https://github.com/kirito787-neet/k90-temp-root)
- [CVE-2026-98260 — NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-98260)
- [KernelSU v3.3.1](https://github.com/tiann/KernelSU/releases/tag/v3.3.1)
- [Zygisk Next v1.5.2](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.5.2)
- [LSPosed v2.2.2](https://github.com/LSPosed/LSPosed/releases/tag/v2.2.2)
- [XApps 1.0.10](https://github.com/Leekin2/XApps/releases/tag/1.0.10)
- [Google Nearby Sharing `UnifiedActivity` 所在组件：com.google.android.gms](https://play.google.com/store/apps/details?id=com.google.android.gms)

## License

本文经验记录采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 分享；引用到的上游代码和二进制遵循各自原许可证。
