# 红米 K80（zorn）PABL-FB 一键引导包

本包参照 `pabl-fb-auto-relock` 与红米 K80 Pro 适配的结构制作，提供 **Redmi K80 标准版（代号 zorn，骁龙 8 Gen 3 / SM8650，国行型号 24117RK2CC）** 专用的离线引导文件与两个批处理入口：

- `一键伪回锁.bat`：体检、备份、非破坏性引导测试、一键刷入、还原原厂。
- `一键还原原厂.bat`：直接进入还原原厂流程。
- `firmware/K80_PABL-FB_lossless_boot.img`：单文件无损尾随引导镜像，把 PABL-FB 前段与 `OS4.0.3.0.XOKCNXM` 原厂 `boot` 尾部合并；已做字节级逆向还原校验（原厂 boot SHA-256 完全一致）。
- `firmware/uefi_zorn_nosb_v4.img`：单独 PABL-FB 前段镜像，用于 `fastboot boot` 非破坏性测试。
- `firmware/abl_OS3.0.300.7.WOKCNXM_zorn.img`：用于打开 NO_AVB 的旧版官方 ABL（来自 zorn 旧版 OS3.0.300.7 全量 OTA）。
- `firmware/Fastboot_GPT_both4_A.bin`：A 槽零空洞 NO_AVB GPT4（`vbmeta_a -> xbmeta_a`、`pvmfw_a/b -> qvmfw_a/b`）。
- `restore/`：原厂 A 槽 GPT4、原厂 `boot` 与原厂 ABL，用于一键还原。

## 关键哈希

```text
firmware/K80_PABL-FB_lossless_boot.img
SHA-256: 0c033da187cec4f0dc5235a2d848ae7dd9b16cebb66e5802c5eb1f54e65c4568

firmware/uefi_zorn_nosb_v4.img
SHA-256: 9d194fc871dc6d0380472ad27763e7394fd248caf5ba0c7122ca55de4696355b

firmware/abl_OS3.0.300.7.WOKCNXM_zorn.img
SHA-256: ca618beb1dc0459668f4faeb2b567d9dc4ad8cfec62d494e7ebbc8f2473bb319

firmware/Fastboot_GPT_both4_A.bin
SHA-256: 581cee3051e4ffc7aa1b98d174187e4681dd0e356fb25ad1a96ba18f2542a5da

restore/Fastboot_GPT_both4_stock_A.bin
SHA-256: a6b2a71e7da771e00b5ac2eadc26a3ffb1908e3b3878a639a110fe69902a82fa

restore/boot_OS4.0.3.0.XOKCNXM_stock.img
SHA-256: b0c005bef433ccf00709526f2b3ba7fffd33d1d795274f3042af024ff0935dd1

restore/abl_OS4.0.3.0.XOKCNXM_stock.img
SHA-256: 515570211333eff86163b8d6daa651bf8141151ded3adf86a7e940045f864b61
```

## 使用前准备

1. 完整解压压缩包到普通目录，不要在压缩包里直接双击。
2. 电脑安装或放入 `platform-tools`：将 Google platform-tools 解压到本目录的 `platform-tools\`，或把 `adb`/`fastboot` 加到 PATH。
3. 手机保持已解锁 Bootloader，电量大于 50%，开启 USB 调试，并授予 FinaSU/KernelSU 的 Shell Root 权限。
4. 先做备份：在菜单选 `[2]`，或按 README 下方的 ADB root 命令手工备份。没有 `backup_zorn\boot_a.img` 与 `backup_zorn\abl_a.img` 时，脚本会拒绝刷入。

## 操作顺序

1. 双击 `一键伪回锁.bat`。
2. 选 `[1]`：`fastboot boot uefi_zorn_nosb_v4.img` 非破坏性测试。检查 N11u 面板显示（1440×3200）、顶部安全区、音量键与 USB Fastboot。
3. 选 `[2]`：ADB Root 备份当前分区到 `backup_zorn\`。
4. 选 `[3]`：输入 `ZORN` 确认，脚本自动执行：
   - `fastboot flash abl firmware/abl_OS3.0.300.7.WOKCNXM_zorn.img`
   - `fastboot flash boot firmware/K80_PABL-FB_lossless_boot.img`
   - `fastboot flash partition:4 firmware/Fastboot_GPT_both4_A.bin`
   - `fastboot reboot`
5. 首次进入 PABL-FB：等待 10 秒同意非商业协议；`PABL Settings` 将 `Primary Boot OS` 设为 `Android (Trailing Boot)`；返回选 `START`。
6. 如果默认 GREEN 无法解密 `/data`，不要清数据。在 PABL Fastboot 执行：
   ```text
   fastboot oem noavb-orange 1
   fastboot oem boot-android
   ```
7. 进入 Android 后，按需安装 `pabl_ota_bridge.zip` 支持 OTA（未随本离线包提供）。

## 还原原厂

双击 `一键还原原厂.bat`，或主菜单选 `[4]`，输入 `RESTORE` 确认。顺序为：

```text
fastboot flash partition:4 restore/Fastboot_GPT_both4_stock_A.bin
fastboot flash boot restore/boot_OS4.0.3.0.XOKCNXM_stock.img
fastboot flash abl restore/abl_OS4.0.3.0.XOKCNXM_stock.img
fastboot reboot
```

## 安全红线

- 不要执行 `fastboot -w`、`fastboot erase userdata`、`fastboot erase metadata`、`fastboot --set-active`。
- 在完整恢复原厂 GPT、原厂 boot、原厂 ABL 并确认可正常开机前，不要执行 `fastboot oem lock`。
- PABL-FB 阶段软件温控不完整，不要在高温、低温或无人看管时长时间停留充电。
- 本包只覆盖 A 槽；B 槽需另做对应 GPT 与恢复文件。
- 首次真机刷入仍建议先做非破坏性 `fastboot boot` 测试；如测试不通过，不要继续写入。
- 本包面向 Redmi K80 标准版（zorn / SM8650），**不要用于 Redmi K80 Pro（miro / SM8750）**，两者 SoC 与固件完全不同。

## 手工备份命令（不依赖菜单 [2]）

手机开启 USB 调试并允许 root 后，在电脑 PowerShell 执行：

```powershell
adb shell
su
mkdir -p /sdcard/Download/zorn_backup
for p in boot_a boot_b init_boot_a init_boot_b vendor_boot_a vendor_boot_b dtbo_a dtbo_b vbmeta_a vbmeta_b vbmeta_system_a vbmeta_system_b abl_a abl_b xbl_a xbl_b uefi_a uefi_b persist modemst1 modemst2 fsg fsc devinfo; do dd if=/dev/block/by-name/$p of=/sdcard/Download/zorn_backup/$p.img; done
exit
exit
adb pull /sdcard/Download/zorn_backup C:\zorn_guide\backup_zorn
```
