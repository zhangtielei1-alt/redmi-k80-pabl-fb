# Redmi K80 标准版 (zorn) PABL-FB 适配

面向红米 K80 标准版（`zorn` / `24117RK2CC` / `24117RK2CG` / POCO F7 Pro）的 [PABL-FB](https://github.com/WASDDestroy/post-abl-fastboot) 设备适配源码与离线引导脚本。K80 标准版使用骁龙 8 Gen 3（SM8650 / `LanaiPkg`），**不是** K80 Pro（`miro` / SM8750 / `PakalaPkg`）。

锁定基线：国行 HyperOS 4 `OS4.0.3.0.XOKCNXM`（Android 17，安全补丁 2026-10-01）。

> 当前状态：适配源码已完成 7 个 Post-ABL DXE 补丁定位、SM8650 平台接入、EDK2 干净构建与 `verify_rebuilt_images.py --device-spec sm8650/xiaomi-zorn` 全量校验（`ALL VERIFICATION CHECKS PASSED.`），并已通过离线状态机模拟；尚未在真机完成 `fastboot boot`、刷入与 Android 启动验证。首次使用请先备份，并先做非破坏性内存引导测试。

## 成品下载

- [GitHub Releases：红米 K80 标准版 PABL-FB 成品包（适配包 + 一键引导包）](https://github.com/zhangtielei1-alt/redmi-k80-pabl-fb/releases/latest)

## 本仓库包含

- `config/devices/sm8650/xiaomi-zorn.json`：K80 标准版声明式设备档案（基线哈希、7 个驱动补丁、内存映射断言等）
- `src_overlay/Platforms/LanaiPkg/`：SM8650 平台构建脚本（`PlatformBuild*.py`）、`Lanai.fdf`、`Lanai.dsc`、`LanaiNoSb.dsc`、ACPI/FDT 清单、`SecProtocolFinderLib` 与 `Device/xiaomi-zorn/`（驱动清单、APRIORI、PCD、内存与配置映射）
- `src_overlay/build_cfg/sm8650.json`：zorn 的 boot payload 压缩与 UEFI 基址配置
- `mu_aloha_sm8650/`：需要并入 `mu_aloha_platforms` 的 SM8650 平台支持种子（`Silicon/QC/Sm8650/QcomPkg`、`Platforms/LanaiPkg/LanaiPkg.dec` 等）
- `tools/pack_trailing.c`：PABL-FB + 原厂 boot 的单文件无损尾随引导打包工具
- `guide/`：Windows 离线引导脚本（`一键伪回锁.bat` / `一键还原原厂.bat`）与备份脚本；大体积二进制见成品引导包
- `docs/adaptation.md`：适配细节、固件哈希、DXE 补丁偏移与验证记录

本仓库不含以下二进制文件：原厂 `boot`、原厂 `abl`、旧版官方 `abl`、原厂 GPT4，以及任何闭源厂商固件。请按下方流程自行从官方 OTA/线刷包提取并构建。

## 适配要点

- 机型：Redmi K80 标准版（`zorn`），SM8650 / `LanaiPkg`（Android DTB：`Qualcomm Technologies, Inc. Pineapple v2 SoC`）
- 显示：1440×3200 CMD-Mode OLED（`Panel_N11u_42_02_0a_amoled_dsc_cmd.xml` / `sprconfig_n11u_42_02_0a_dsc_cmd.xml`），顶部安全区 120px
- SMBIOS：`Xiaomi` / `Redmi K80` / `zorn`
- 内存布局：保留原厂 `0xA7000000` 的 UEFI 区域作为 `FD Reserved I`（供 SEC 阶段 `SecProtocolFinderLib` 扫描原厂 `XBLCore.te`），PABL-FB 新 UEFI 放在 `0xFF300000 / 0x00400000`；`DXE Heap = 0xB8000000 / 0x1BA00000`、`UEFI RESV = 0xA7ED9000 / 0x00127000`、`Kernel Log = 0xF9000000 / 0x00200000`、`Display Reserved = 0xFC400000 / 0x02B00000`
- 没有 EXFG 外置电量计：使用 PMIC 原生电量计路径，`QcomChargerDxeLA` 固定 25 °C、默认电池 ID 50000 Ω，并让 `ProjectInfo` 返回项目代号 3（`PlatformN11U`）
- 7 个驱动补丁：`ClockDxe`、`SPMIDxe`、`QcomWDogDxe`、`UFSDxe`、`UsbConfigDxe`、`PmicDxe`、`QcomChargerDxe`（`QcomChargerDxeLA.efi`）；详见 `docs/adaptation.md`
- 64 个原厂 DXE、72 个 RawFiles、Android DTB 与 `vendor_boot.img` 均由官方 `OS4.0.3.0.XOKCNXM` 全量 OTA 严格校验提取

## 构建

1. 准备上游 PABL-FB 仓库（`WASDDestroy/post-abl-fastboot`，本适配基于 `v3.1.0` 目录）与 `mu_aloha_platforms` 工作区（PABL-FB 锁定的 `14ef986c8dd29dd82ef3067a1ebaa9cdd02450c1`）。
2. 把 `mu_aloha_sm8650/` 下的文件放入 `mu_aloha_platforms/` 对应位置（`Silicon/QC/Sm8650/` 与 `Platforms/LanaiPkg/`），提交到工作区 git 并把 `MU_ALOHA_COMMIT` 指向该提交（或把 `silicon_seed_from` 改为可用的种子目录）。
3. 把本仓库的 `src_overlay/` 与 `config/` 覆盖到 PABL-FB 仓库。
4. 提取并打补丁：

```bash
python3 scripts/extract_dxe.py --device sm8650/xiaomi-zorn --firmware /path/to/zorn-fw
```

`zorn-fw` 可以是官方 OTA `.zip`、解包目录（含 `uefi.img` 与 `vendor_boot.img`）或本地提取目录；脚本会按 `xiaomi-zorn.json` 锁定哈希校验，并按 7 个补丁表严格改写驱动。

5. 构建与校验：

```bash
WORK_DIR=/path/to/edkii_work \
MU_ALOHA_COMMIT=<含 Sm8650/LanaiPkg 的 mu_aloha 提交> \
ALLOW_SHALLOW_VERSION=1 PABL_FB_VERSION_CODE=1 \
bash scripts/build.sh --device sm8650/xiaomi-zorn --clean
python3 scripts/verify_rebuilt_images.py --device-spec sm8650/xiaomi-zorn
```

校验脚本应输出：`ALL VERIFICATION CHECKS PASSED.`。构建产物：

```text
output/target/product/sm8650/xiaomi-zorn/nosb_debug/images/uefi_zorn_nosb_v4.img
```

## 引导包与还原

`guide/` 下脚本会检查以下文件，缺失时会拒绝刷入。请由成品引导包提供，或自行生成：

```text
guide/firmware/uefi_zorn_nosb_v4.img                    # 上述构建产物
guide/firmware/K80_PABL-FB_lossless_boot.img            # tools/pack_trailing.c 打包生成
guide/firmware/abl_OS3.0.300.7.WOKCNXM_zorn.img         # 旧版 OS3.0.300.7 全量 OTA 的 abl 分区
guide/firmware/Fastboot_GPT_both4_A.bin                 # gpt_tool.py 生成的 NO_AVB GPT4 A 槽
guide/restore/Fastboot_GPT_both4_stock_A.bin            # 原厂 A 槽 GPT4（回滚用）
guide/restore/boot_OS4.0.3.0.XOKCNXM_stock.img          # 原厂 boot.img
guide/restore/abl_OS4.0.3.0.XOKCNXM_stock.img           # 原厂 abl.img
```

单文件引导镜像可以由 `tools/pack_trailing.c` 生成：

```bash
clang -O2 -I android_ota/src \
  tools/pack_trailing.c android_ota/src/trailing_boot_host.c android_ota/src/crypto_util.c \
  -lz -o pack_trailing
./pack_trailing uefi_zorn_nosb_v4.img boot_OS4.0.3.0.XOKCNXM_stock.img K80_PABL-FB_lossless_boot.img
```

## 使用引导脚本

1. Windows 10/11 解压成品引导包，把 Google `platform-tools` 解压到 `platform-tools\`，或把 `adb`/`fastboot` 加入 PATH。
2. 手机已解锁 Bootloader、已 Root（FinaSU/KernelSU 授予 Shell Root）、开启 USB 调试。
3. 双击 `一键伪回锁.bat`：
   - `[2]` 先做 ADB Root 只读备份，确认生成 `backup_zorn\boot_a.img` 与 `abl_a.img`
   - `[1]` 做 `fastboot boot` 非破坏性测试
   - `[3]` 输入 `ZORN` 正式写入：旧 ABL → 单文件引导镜像 → NO_AVB GPT4
4. 首次进入 PABL-FB 同意协议后，把 `Primary Boot OS` 设为 `Android (Trailing Boot)`，再启动。
5. 若默认 GREEN 无法解密 `/data`，不要清数据，在 PABL Fastboot 尝试：

```text
fastboot oem noavb-orange 1
fastboot oem boot-android
```

6. 还原原厂：双击 `一键还原原厂.bat`，输入 `RESTORE`。

仅支持 Redmi K80 标准版（zorn）国行 A 槽。**不要执行** `fastboot -w`、清 `userdata`/`metadata`、`fastboot --set-active`，恢复原厂前不要回锁 Bootloader。PABL 阶段电池温度保护不完整，**禁止高温、低温或无人值守长时间充电**。

## 致谢与许可

- 上游项目：[WASDDestroy/post-abl-fastboot](https://github.com/WASDDestroy/post-abl-fastboot)（原作者 coolapk@WASD_Destroy）
- 平台支持基础：[Project-Aloha/mu_aloha_platforms](https://github.com/Project-Aloha/mu_aloha_platforms)（SM8650 / LanaiPkg 参考）
- 自动化脚本思路参考：[xuyi726/pabl-fb-auto-relock](https://github.com/xuyi726/pabl-fb-auto-relock)（coolapk@許憶）
- 本仓库遵循 PABL-FB 非商业个人使用许可协议，完整文本见 `LICENSE` 与 `THIRD_PARTY_NOTICES.md`。`LICENSE-AUTO-RELOCK.txt` 保留自动脚本的特别禁止收费声明与署名。
- 严禁使用本仓库或其衍生脚本给他人收费代刷、倒卖或删除原作者/二改作者署名；仅限个人非商业学习与自用。
