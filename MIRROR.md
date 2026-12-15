# Picofly（μsk）源码镜像 / backup

备份仓，内容来自 [rehius/usk](https://github.com/rehius/usk)（作者 Rehius，Unlicense / 公有领域）。

## 分支怎么放

| 分支 | 内容 |
|---|---|
| `main` | 上游全部历史 + 本说明和同步脚本（默认分支） |
| `upstream` | **纯净的上游 main**，每次同步强制对齐，不掺任何本地修改 |
| tag | 上游全部 10 个版本：`PicoFly_2.7_2023.05.22_12-12` … `PicoFly_2.80_2024.09.04_04-12` |

当前镜像的上游 HEAD：`d3dca67`（2024-09-04，Update boot_detect.c）。

要看源码就看根目录，`main.c` / `glitch.c` / `payload.c` / `emmc.pio` / `pins.h` / `board_detect.c` 都在。想要和上游一字节不差的版本就 `git checkout upstream`。

## 自动同步

`.github/workflows/mirror.yml`：本仓有提交时、手动 dispatch、每周一 03:00 UTC 各跑一次，把上游 `main` 强推到 `upstream`、把 tag 全量同步过来。

## 为什要备份

任天堂 2026-11 以 DMCA 把 `Ansem-SoD/Picofly`（只放 uf2 的发布仓）整网 144 个仓库下架，那个仓返回 451；**源码仓 `rehius/usk` 还在**，这个仓就是为了防它哪天也消失。

## 构建

pico-sdk + arm-none-eabi-gcc：`cmake -B build -DPICO_SDK_PATH=<sdk> && cmake --build build -j`；上游自带 `.github/workflows/build.yml` 也能直接出 uf2。
