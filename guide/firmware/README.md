guide firmware/ restore/ 目录说明：

本目录二进制文件较大，未随源码仓库提交；请从成品引导包获取，或按仓库根 README 自行构建/提取：

- `uefi_zorn_nosb_v4.img`：PABL-FB v4 单文件前段镜像（`build.sh --device sm8650/xiaomi-zorn`）
- `K80_PABL-FB_lossless_boot.img`：`tools/pack_trailing` 生成的单文件无损尾随引导镜像
- `abl_OS3.0.300.7.WOKCNXM_zorn.img`：zorn 旧版官方 ABL（OS3.0.300.7 全量 OTA 的 payload `abl` 分区）
- `Fastboot_GPT_both4_A.bin`：NO_AVB GPT4（A 槽，`gpt_tool.py patch --both --fastboot-both`）
