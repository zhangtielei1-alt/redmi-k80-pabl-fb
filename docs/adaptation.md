# Redmi K80 标准版 (zorn) 适配记录

## 固件基线

- 机型：Redmi K80 标准版（代号 `zorn`，国行型号 `24117RK2CC` / 全球 `24117RK2CG` / POCO F7 Pro），SM8650-AB（Snapdragon 8 Gen 3）
- 版本：`OS4.0.3.0.XOKCNXM`（Android 17，安全补丁 `2026-10-01`）
- 构建指纹：`Redmi/zorn/zorn:17/CP2A.260605.016/17OS4.0.261106.163050361.QCPECN.S:user/release-keys`
- 官方 OTA：`zorn-ota_full-OS4.0.3.0.XOKCNXM-user-17.0-3e3ae497fc.zip`
- Android DTB：`Qualcomm Technologies, Inc. Pineapple v2 SoC`
- 平台包：`LanaiPkg`（`Silicon/QC/Sm8650`），UEFI 构建 `BOOT.MXF.2.1 / LanaiLAA / CLANG160LINUX`

## 锁定哈希

| 文件 | SHA-256 |
| --- | --- |
| `uefi.img`（OTA 原始分区） | `781057d7ea497c11b36ed04d7b54dd2b007703013c3c6039349f8ff0d267e355` |
| `uefi.elf`（去尾零，配置锁定值） | `32d132d28c9885df5a5793d4200f282c153dfebd841c4e5ee33ee621a157ef10` |
| `vendor_boot.img` | `88a64734feb09f1c1fe99447a32942b2860a398b769e23eec58efea1264d1fce` |
| Android DTB（目标 DTB） | `451d15ec5932f66ff21728fb128e741fefb59c795730bdb31e2ceceb9e40b231` |
| `boot.img` | `b0c005bef433ccf00709526f2b3ba7fffd33d1d795274f3042af024ff0935dd1` |
| `init_boot.img` | `37394143ca434d2bca63922972ff74f21706257ca53c1605fe5e534f96bb2a94` |
| `dtbo.img` | `25b59fd007ac3a79c292ba646725679af18a6d13ae53fbeb6be97aab189f460c` |
| `abl.img`（OS4.0.3.0 原厂） | `515570211333eff86163b8d6daa651bf8141151ded3adf86a7e940045f864b61` |
| `abl.img`（OS3.0.300.7 旧版，NO_AVB 用） | `ca618beb1dc0459668f4faeb2b567d9dc4ad8cfec62d494e7ebbc8f2473bb319` |

## GPT4 与引导镜像

zorn 的官方线刷包中未单独提供 `gpt_main4.bin`，但提供了官方 `gpt_backup4.bin` 与 `rawprogram4_WIPE_PARTITIONS.xml`。适配时由官方 `gpt_backup4.bin` 按标准 GPT 主/备份对称关系重建主 GPT4（PMBR + 主头 + 分区数组，CRC 由 `gpt_tool.py` 校验，分区布局与 `rawprogram4_WIPE_PARTITIONS.xml` 一致；`last_parti` 按 Qualcomm 原厂惯例保持未展开，`fastboot flash partition:4` 的 compacted `gpt_both` 由 stock fastboot 自动展开）。由此生成：

- `Fastboot_GPT_both4_A.bin`（NO_AVB A 槽：`vbmeta_a -> xbmeta_a`；zorn 的 LUN4 没有 `pvmfw` 分区）：SHA-256 `581cee3051e4ffc7aa1b98d174187e4681dd0e356fb25ad1a96ba18f2542a5da`
- `Fastboot_GPT_both4_stock_A.bin`（原厂 stock 布局、原厂 A/B 属性、`active_slot=a`）：SHA-256 `a6b2a71e7da771e00b5ac2eadc26a3ffb1908e3b3878a639a110fe69902a82fa`
- `NoAvb_GPT_main4_A.bin`（未压缩 NO_AVB 主表，24 KiB）：仅用于检查/参考
- `gpt_main4_stock_zorn.bin`（重建的原厂主 GPT4，24 KiB）：仅用于检查/参考

## 适配细节

- 显示：1440×3200 CMD-Mode OLED，`Panel_N11u_42_02_0a_amoled_dsc_cmd.xml` / `sprconfig_n11u_42_02_0a_dsc_cmd.xml`，180×168 控制台，顶部安全区 120px
- SMBIOS：`Xiaomi` / `Redmi K80` / `zorn`，SKU `24117RK2CC`
- 内存映射：`UEFI FD = 0xFF300000 / 0x00400000`，`FD Reserved I = 0xA7000000 / 0x00400000`，`FD Reserved II = 0xA7400000 / 0x00200000`，`DXE Heap = 0xB8000000 / 0x1BA00000`，`UEFI RESV = 0xA7ED9000 / 0x00127000`，`Kernel Log = 0xF9000000 / 0x00200000`，`Display Reserved = 0xFC400000 / 0x02B00000`
- 配置映射：`DloadCookieAddr = 0x01FD9000`，`DRAM_CLK_PERIOD_ADDR = 0x240BA050`，`SharedIMEMBaseAddr = 0x146AA000`，`UsbFnIoRevNum = 0x00010001`，`EnableDisplayImageFv = 0x0`
- 安全启动/AVB：`supports_no_avb = true`，`has_xiaomi_miproduct_noavb_patch = true`；`OemPlatformLibXiaomi` 运行时处理一阶段 `InjectMiProductMountEntries` / `0x0004D401` 特征
- zorn 无 `EXFG` 外置电量计，电量与电池温度由 PMIC/QBG 路径提供；`PmicDxe` 不添 EXFG 跳板

### DXE 补丁（`verify.dxe_binary_patches` 与 `patched_dxe_sha256`）

- `ClockDxe @0xA6F4 -> 000080d2c0035fd6`（`Clock_InitCESTA` 直接返回成功；`Clock_Init` 在 `0x7D3C` 调用；与 Project-Silicium/Device-Binaries PR #186 的 Redmi K80 ClockDxe 补丁字节一致）
- `SPMIDxe @0x0154C / 0x02E58 -> 00008052c0035fd6`（SPMI 协议 `ReadModifyWriteLongByte` 包装器与每通道二次 SPMI 初始化循环改为 `mov w0,#0; ret`）
- `QcomWDogDxe @0x022A4 -> 00008052c0035fd6`（DriverEntry 的看门狗协议获取/二次初始化辅助函数直接返回成功，`WDogIntf` 保持空，所有看门狗操作为空操作）
- `UFSDxe @0x0B008 / 0x12164 / 0x1A4B0`（保留 ABL UFS 状态、跳过二次 IOMMU/复位分支、`ExitBootServices` 回调改为 `mov w0,#0; ret`）
- `UsbConfigDxe @0x041E8 / 0x0561C -> 96000014 / 0d000014`（跳过二次 USB IOMMU 绑定与 `ExitBootServices` 中 detach USB0 域的分支）
- `PmicDxe @0x143EC / 0x1DAB4 -> 00008052c0035fd6`（`pm_post_pmic_initialization` 与 SPMI 长写包装入口改为 `mov w0,#0; ret`）
- `QcomChargerDxe @0x08A80 / 0x0E8A0 / 0x0F00C / 0x0F014`（`ChargerPlatform_GetProjectType` 返回 `3` = `PlatformN11U`；`ChargerLibTarget_GetBatteryID` 返回 50000 Ω；`BATT_THERM` ADC 调用跳过并固定 `25 °C`）

各补丁的原始字节、补丁后哈希与反汇编依据见 `config/devices/sm8650/xiaomi-zorn.json` 与适配过程记录。

### 验证记录

- `extract_dxe.py --device sm8650/xiaomi-zorn --firmware <OS4.0.3.0 OTA/解包目录>`：64 个原厂 DXE，7 个严格打补丁，72 个 RawFiles，DTB 校验通过
- `verify_rebuilt_images.py --device-spec sm8650/xiaomi-zorn`：`ALL VERIFICATION CHECKS PASSED.`
- 单文件尾随引导镜像：`pack_trailing` 字节级逆向还原校验通过（`roundtrip=EXACT`），原厂 boot SHA-256 一致
- 离线状态机模拟（备份门禁、非破坏测试、ABL/boot/GPT 写入、尾随 Android 启动与原厂回滚）全流程通过

尚未完成：真机 `fastboot boot`、N11u 面板目检、旧 ABL 的 NO_AVB 判定、Android 启动、FBE 解密与 OTA 迁移。
