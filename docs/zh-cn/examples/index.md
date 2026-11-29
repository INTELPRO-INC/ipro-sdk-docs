---
title: "示例"
description: V2.4.1 随附的 49 个 FreeRTOS 应用：可在 IPRO7AI Reef EVK 上运行的 9 个应用、Thread 与经典蓝牙的 5 个应用各有一页，其他应用列出所需的开发板。
migrate_from:
  - "applications.html"
not_migrated:
  - "applications.html#ipro-ble-img-capture"
---

# 示例

SDK 随附 49 个 FreeRTOS 应用，其中 41 个以 IPRO7／IPRO7AI 为目标、8 个以 IPRO6 系列（IPRO6S、IPRO6M）为目标。每个应用都是 `apps/` 下的独立目录，包含 `.config`、`CMakeLists.txt` 与 `Makefile`。可在 [IPRO7AI Reef EVK V4.0](../hardware/boards/reef-evk.md) 上运行的 9 个应用各有一页，写明构建、烧录与运行的步骤；[Thread](#thread) 与[经典蓝牙](#bt-classic)应用中有 5 个各有一页，内容取自应用的 README；其他应用需要别的开发板，只列在[其他开发板的应用](#other-boards)中。

## 在 Reef 上构建 { #overview }

多数应用的默认 `.config` 针对其他开发板，Reef 使用应用目录中的 Reef 配置文件，以 `DEFCONFIG=` 选用：

```bash
make -C apps/bluetooth/ble/ipro_ble_remote DEFCONFIG=defconfig_reef
```

| 项目 | 规则 |
|---|---|
| 构建目录 | `DEFCONFIG=defconfig_<名称>` 构建到 `build_<名称>/`，`.config` 不变；不加 `DEFCONFIG=` 时构建到 `build/` |
| 镜像 | `<构建目录>/build_out/<应用>_IPRO7.bin`（IPRO6S 应用为 `_IPRO6.bin`） |
| 直接用 `make` 构建 Reef 版本 | 只有 `ipro7ai_reef_demo`、`ipro_reef_teach` 与 `ipro_agora_sentino`；其他应用不加 `DEFCONFIG=` 会构建成 IPRO7 EVB 或 IPRO7AI EVK 版本 |
| 烧录 | `--chipname ipro7 --chip-variant IPRO7AI`；分区表、boot2 与 mfg 数据见各应用页面 |
| 控制台 | U6 的 UART0：除 `ipro7_jpeg_decode` 为 921600、`ipro7_154_sniffer` 为 2,000,000 外，Reef 配置都是 115200 baud |
| 一次完成 | `./build_freertos.sh -d defconfig_reef build flash monitor ipro_throughput_test`，自动选用 `--chip-variant IPRO7AI`，以 `-P` 指定分区表；无法写入 boot2 与 mfg 数据（见[工具命令行](../reference/tools.md)） |

下载模式、控制台接线与首次烧录见 [Reef 快速上手](../hardware/boards/reef-evk.md#quick-start)。

## Reef EVK 示例 { #reef }

<!-- BEGIN generated: examples-reef -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro7ai_reef_demo`](ipro7ai_reef_demo.md) | Reef 出厂固件：RGB LED、按键、扬声器与耳机、PDM 与耳麦麦克风、microSD、OV5640 摄像头各有一组 shell 命令；`mic usb` 让开发板成为 USB 麦克风，`mic sdrec` 把录音保存为 SD 卡上的 WAV 文件 | Reef（`.config`）；Reef＋IPRO6S FIN 卡（`defconfig_wifi_ipro6s`：Wi-Fi 与 RTSP 摄像头视频流） | UART 115200 |
| [`ipro_reef_teach`](ipro_reef_teach.md) | Reef 的 Edge AI 固件：一个镜像包含三个 Teach 工具，`image`（USB 摄像头＋图像分类）、`voice`（声纹识别）与 `sensor`（传感器分类），启动时根据 Flash 中保存的模式选择其一运行，由 IPRO AI Studio 操作。完整操作见 [IPRO AI Teach](../teach/index.md) | Reef（`.config`）；`image` 模式需要 OV5640 摄像头 | UART 115200 |
| [`ipro_ble_remote`](ipro_ble_remote.md) | GATT 参考应用：LED、按键、环境、UART、摄像头图像与图像上传服务；Reef 版另有 Reef 硬件服务与 BLE A/B OTA。附带 Android 演示 App `ipro_remote_demo.apk`。教程见[第一个 BLE 应用](../tutorials/first-ble-app.md) | Reef（`defconfig_reef`：WS2812、摄像头、SD 卡、音频与 BLE A/B OTA）；`.config`、`defconfig` 对应 IPRO7 EVB | UART 115200 |
| [`ipro_throughput_test`](ipro_throughput_test.md) | 双板 BLE 吞吐量测试：1M／2M／Coded PHY、DLE、ATT MTU 247。教程见 [BLE 吞吐量测试](../tutorials/ble-throughput.md) | 两块 Reef（`defconfig_reef`）；`.config` 对应 IPRO7 EVB | UART 115200 |
| [`ipro_le_audio_headset`](ipro_le_audio_headset.md) | LE Audio unicast 耳机：BAP unicast server、PACS、ASCS、CAP、CSIP、VCP，LC3 解码后由 DAC 输出。教程见 [LE Audio 入门](../tutorials/le-audio.md) | Reef（`defconfig_reef`：DAC 输出到耳麦插孔与扬声器）；`.config`、`DAC.config`、`UAC.config` 对应 IPRO7 EVB | UART 115200 |
| [`ipro7_uvc_cam`](ipro7_uvc_cam.md) | USB 网络摄像头：OV5640、ISP、硬件 MJPEG、USB Video Class；另一个 Reef 配置在 NPU 上运行石头剪刀布并画进画面。教程见 [USB 网络摄像头与石头剪刀布](../tutorials/usb-webcam.md) | Reef（`defconfig_reef_ov5640`：网络摄像头；`defconfig_reef_rps`：石头剪刀布）；`.config` 对应 IPRO7 EVB 搭配 SC101IOT | Reef：UART 115200<br>`.config`：UART 921600 |
| [`ipro7_jpeg_decode`](ipro7_jpeg_decode.md) | 用软件（TJpgDec）把 JPEG 解码成 RGB565／RGB888，附格式探测、内置测试图与主机端工具；IPRO7 的 MJPEG 硬件只能编码 | Reef（`defconfig_reef`）；`.config` 对应 IPRO7AI EVK | UART **921600** |
| [`ipro_ai_link`](ipro_ai_link.md) | IPRO AI Studio“Run on board”的板端固件：从 microSD（`sd:/`）加载 `.inm` 模型与输入、在 NPU 上推理、输出原始结果；也可在控制台手动操作 | Reef（`defconfig_reef`）；`.config` 对应 IPRO7 EVB | UART 115200（另有 USB CDC 控制台） |
| [`ipro_agora_sentino`](ipro_agora_sentino.md) | Sentino 云端 AI 语音对话：BLE 配网、经 IPRO6S FIN 卡连接 Wi-Fi、MQTT 登录、Agora RTC 实时语音；需另备 Sentino 设备三元组与 AOSL 核心 | Reef＋IPRO6S FIN 卡（`.config`，`make` 或 `make BOARD=reef`）；`BOARD=evk` 对应 IPRO7AI EVK（可构建，未经板上验证） | Reef：UART 115200 |
<!-- END generated: examples-reef -->

## Thread { #thread }

一块 IPRO6S EVK 与两块 Reef V4 组成的 Thread Border Router 环境，接线与操作顺序见 [Thread Border Router](../guides/thread-matter.md#border-router)。

<!-- BEGIN generated: examples-thread -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro6s_thread_border_router`](ipro6s_thread_border_router.md) | Thread Border Router：IPRO6S 运行 OpenThread 主机（Thread 1.4），经 UART（Spinel）使用外接的 RCP，以 Wi-Fi 为骨干网络；Border Routing、mDNS／DNS-SD、SRP、Border Agent，Wi-Fi 配置文件与 Thread 网络保存在 Flash 中。三块开发板的连接见 [Thread Border Router](../guides/thread-matter.md#border-router) | IPRO6S EVK＋Reef V4（RCP）＋Reef V4（Thread 设备） | UART 115200 |
| [`ipro7_uart_rcp`](ipro7_uart_rcp.md) | OpenThread RCP：IPRO7 的 802.15.4 无线电，由 Thread 主机经 UART1（J_IO 第 13／15 脚，1,000,000 波特）以 Spinel 驱动；IPRO6S Thread Border Router 的无线电 | Reef V4（`defconfig_reef`） | UART 115200 |
| [`ipro_thread_ftd_cli`](ipro_thread_ftd_cli.md) | Full Thread Device（可担任 router），控制台提供 OpenThread CLI（`ot ...`）；首次启动时建立内置的演示网络，之后从 Flash 重新加入。Thread Border Router 演示中的 Thread 设备 | Reef V4（`defconfig_reef`） | UART 115200 |
| [`ipro7_154_sniffer`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/networking/thread/ipro7_154_sniffer) | 802.15.4 抓包：只收不发，把一个信道（11–26）上的每一帧连同 RSSI、LQI 与时间发送到电脑；IPRO Workbench 0.4.0（在本版之后发布）将其保存为 pcapng 并用 Wireshark 打开。数据流格式见应用的 README | Reef V4（默认配置） | UART 2,000,000（二进制数据流与 shell 共用） |
<!-- END generated: examples-thread -->

## 经典蓝牙 { #bt-classic }

IPRO6S EVK 上的经典蓝牙（BR/EDR）示例，用 `--chipname ipro6` 烧录；控制器与启动顺序见 [IPRO6S 经典蓝牙](../guides/ble.md#ipro6s-btdm)。

<!-- BEGIN generated: examples-bt-classic -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro6s_bt_spp`](ipro6s_bt_spp.md) | IPRO6S 经典蓝牙（BR/EDR）Serial Port Profile：手机或电脑配对后打开串口，收到的数据打印在控制台并回显，`spp send` 反向发送；Secure Simple Pairing，配对信息保存在 Flash 中。见 [IPRO6S 经典蓝牙](../guides/ble.md#ipro6s-btdm) | IPRO6S EVK（`defconfig_evk`） | UART 115200 |
| [`ipro6s_bt_a2dp_sink`](ipro6s_bt_a2dp_sink.md) | IPRO6S 作为蓝牙音箱：A2DP sink，SBC 解码为 16 位 PCM，经 I2S（GPIO0／1／3）输出给外接 DAC；AVRCP 播放、暂停、下一首、上一首与曲名；Secure Simple Pairing，配对信息保存在 Flash 中 | IPRO6S EVK（`defconfig_evk`） | UART 115200 |
<!-- END generated: examples-bt-classic -->

## 其他开发板的应用 { #other-boards }

以下应用没有 Reef 配置，需要表中所列的开发板；点击名称可打开 GitHub 上的源码。这些开发板的供应请联系 INTELPRO。

### BLE { #ble }

<!-- BEGIN generated: examples-ble -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro_ble_transparent`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/bluetooth/ble/ipro_ble_transparent) | UART／BLE 透明传输桥接，通过 AT 命令配置（AT 命令走 USB CDC） | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_ble_hid_keyboard`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/bluetooth/ble/ipro_ble_hid_keyboard) | HID over GATT 键盘 | 需要 IPRO7 EVB | UART 115200 |
<!-- END generated: examples-ble -->

### 音频与语音 { #audio }

<!-- BEGIN generated: examples-audio -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro_pdm_mic_demo`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/multimedia/ipro_pdm_mic_demo) | PDM 麦克风采集、DAC 播放、经 BLE 以 LC3 传输音频流、SMP 配对、PDS31 休眠与绑定重连；Android 示例 App 源代码在 `tools/android/IproMicDemo/`。Reef 上的录音与播放见 `ipro7ai_reef_demo` 的 `mic` 命令 | 需要 IPRO7 EVB（`.config`）或 IPRO7AI EVK（`make BOARD=evk`） | EVB：UART 115200<br>EVK：UART 921600 |
<!-- END generated: examples-audio -->

### 平台与开发板 { #platform }

<!-- BEGIN generated: examples-platform -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro7_demo`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro7_demo) | 全芯片参考：PWM、SPI、I2S、LCD、音频 ADC／DAC、USB 设备（CDC、HID、MSC、UAC、UVC）、文件系统、TRNG、DSP 等，各有 shell 命令 | 需要 IPRO7 EVB；另有 `defconfig_boot2_nopsram`、`defconfig_boot2_ota`、`defconfig_nist_fulltest`、`defconfig_security_cert` | UART 115200 |
| [`ipro7ai_evk_demo`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro7ai_evk_demo) | IPRO7AI EVK bring-up：LCD、摄像头、麦克风、扬声器与 SD 卡；`config_bt` 加上 BLE 与 LE Audio | 需要 IPRO7AI EVK | `.config`：UART 921600<br>`config_*`：UART 115200 |
| [`ipro7ai_evk_launcher`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro7ai_evk_launcher) | 摄像头、LCD、麦克风与扬声器集成在单一镜像中，通过 NPU 识别手势切换页面 | 需要 IPRO7AI EVK | UART 921600 |
| [`ipro7ai_sensor_tag_demo`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro7ai_sensor_tag_demo) | 读取 6 轴 IMU、电量计、按键，控制 LED 与蜂鸣器；每秒 20 行 `名称:数值` 经开发板的 USB 输出，IPRO Workbench 0.2.1 的传感器仪表板按 `dashboard.yaml` 排版；经开发板的 USB 以 `tools/ipro_dl.py` 烧录 | 需要 IPRO7AI Sensor Tag | 开发板的 USB（CDC） |
<!-- END generated: examples-platform -->

### AI 与图像 { #ai-vision }

<!-- BEGIN generated: examples-ai-vision -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro7ai_evk_person_detect`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/ai/ipro7ai_evk_person_detect) | 摄像头预览显示在 LCD 上，叠加 NPU 运行 YOLOv8 得到的人形／宠物框 | 需要 IPRO7AI EVK | UART 115200 |
| [`ipro7ai_evk_rps`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/ai/ipro7ai_evk_rps) | 与 NPU 上的 int8 CNN 玩石头剪刀布，附模型与训练脚本；Reef 上的同一个游戏为 `ipro7_uvc_cam` 的 `defconfig_reef_rps` | 需要 IPRO7AI EVK | UART 921600 |
| [`ipro_speaker_recog`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/ai/ipro_speaker_recog) | 用 NPU 识别说话人，模型放在 mfg 分区；Reef 上的声纹识别为 `ipro_reef_teach` 的 `voice` 模式 | 需要 IPRO7 EVB | UART 921600 |
<!-- END generated: examples-ai-vision -->

### 网络与 IPRO6 系列 { #networking }

<!-- BEGIN generated: examples-networking -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro7_sdio_wifi`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro7_sdio_wifi) | IPRO7 作为 SDIO 主机、IPRO6S 作为 Wi-Fi 无线电，提供 lwIP 网络接口 `iproeth0` 与 DHCP。Reef 上的同等功能为 `ipro7ai_reef_demo` 的 `defconfig_wifi_ipro6s` | 需要 IPRO7 EVB 与 IPRO6S | UART 115200 |
| [`ipro6_demo`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro6_demo) | IPRO6S Wi-Fi station／soft-AP 与 shell；`defconfig_ipro6_lpwifi` 加上 DTIM 省电，`defconfig_ipro6_lp` 为低功耗演示；`defconfig_ipro6m_evk_lcd` 是 IPRO6M EVK 的 LCD、摄像头与 UVC | 需要 IPRO6S EVK（见 [IPRO6S](../hardware/chips/ipro6s.md)）；`defconfig_ipro6m_evk_lcd` 需要 IPRO6M EVK | UART 115200 |
| [`ipro6_if_wifi`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro6_if_wifi) | IPRO6S Wi-Fi 桥接到主机：SDIO（`defconfig_ipro6_sdio`，也是 Reef FIN 卡的固件）或 USB（`defconfig_ipro6_usb`） | IPRO6S EVK；FIN 卡（`defconfig_ipro6_sdio`，以 `--chipname ipro6` 烧录，见 [IPRO6S](../hardware/chips/ipro6s.md)） | UART 115200 |
| [`ipro6_fmac`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro6_fmac) | 面向 Linux cfg80211 主机的 FullMAC 固件（`defconfig_ipro6_fmac`）及其 Flash 加载程序（`defconfig_ipro6_fmac_loader`）；Linux 驱动程序不在 SDK 内 | 需要 IPRO6S EVK | UART 115200 |
| [`ipro6m_evk_imagelink`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro6m_evk_imagelink) | IPRO6M EVK 图传：一块用 OV5640 拍摄、压缩成 320×176 MJPEG，经 IPRO NOW（无需接入点）发送到另一块，直接解码到它的 ILI9341 LCD。两块烧录同一份固件，接收端自动配对最近的摄像头，重启后仍记得；`tools/wifi/imagelink` 可在电脑上代替任意一块 | 需要两块 IPRO6M EVK（`defconfig_ipro6m_evk`） | UART 115200 |
| [`ipro6m_evk_bench`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/platform/ipro6m_evk_bench) | IPRO6M EVK 测量套件：用 iperf 2 测 Wi-Fi 吞吐量（TCP／UDP、双向），并可保持在七种电源状态之一；电脑端工具 `tools/ipro6m_evk_bench` 运行四项 iperf 测试与 PPK2 功耗测量并生成报告 | 需要 IPRO6M EVK（`defconfig_ipro6m_evk`） | UART 115200 |
<!-- END generated: examples-networking -->

IPRO6 系列的应用（IPRO6S EVK、IPRO6M EVK）用 `--chipname ipro6` 烧录；构建与配置见 [IPRO6S](../hardware/chips/ipro6s.md)。两个 IPRO6M EVK 应用都以 `DEFCONFIG=defconfig_ipro6m_evk` 构建，例如 `make -C apps/platform/ipro6m_evk_imagelink DEFCONFIG=defconfig_ipro6m_evk`。

### 测试与 bring-up 程序 { #test-apps }

<!-- BEGIN generated: examples-test-apps -->
| 应用 | 用途 | 开发板与配置 | 控制台 |
|---|---|---|---|
| [`ipro_unit_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_unit_test) | HAL 与公共组件的单元测试，结束时打印 `ALL TESTS PASSED` 或 `SOME TESTS FAILED` | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_ai_bench`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_ai_bench) | 整个模型在 NPU 与 CPU 上的推理时间对比 | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_npu_yolo`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_npu_yolo) | NPU 上的 YOLOv8 人形／宠物检测 | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_tflm_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_tflm_test) | TensorFlow Lite Micro 搭配 NMSIS-NN 内核的模型性能测试 | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_tflm_yolo`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_tflm_yolo) | 用 TensorFlow Lite Micro 在 CPU 上运行 YOLOv8 | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_nmsis_nn_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_nmsis_nn_test) | NMSIS-NN 算子测试 | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_tinymaix_demo`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_tinymaix_demo) | TinyMaix INT8 MNIST 推理（`nn_info`、`nn_run`、`nn_benchmark`） | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_gh7007_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_gh7007_test) | GH7007 5 英寸 SPI LCD bring-up | 需要 IPRO7 EVB | USB CDC |
| [`ipro_gh7007_video`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_gh7007_video) | 在 GH7007 面板上播放 SD 卡中的视频 | 需要 IPRO7 EVB | USB CDC |
| [`ipro_epd_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_epd_test) | GDEY0213F52 2.13 英寸电子纸 bring-up | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_epd_el036`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_epd_el036) | EL036MF1 电子纸 bring-up | 需要 IPRO7 EVB | UART 921600 |
| [`kw307_radar_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/kw307_radar_test) | KW307 24 GHz 雷达模块（UART） | 需要 IPRO7AI EVK | UART 115200 |
| [`mpu6500_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/mpu6500_test) | MPU-6500 IMU（I2C；`mpu_init`、`mpu_read`、`mpu_stream`） | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_enc28j60_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_enc28j60_test) | ENC28J60 SPI 以太网 bring-up，收发原始数据包 | 需要 IPRO7 Arduino 开发板 | USB CDC |
| [`ipro_pio_sdh_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_pio_sdh_test) | 软件（PIO）SD 主机与硬件 SDH 同时挂载的文件系统测试 | 需要 IPRO7 EVB | USB CDC |
| [`ipro_sdio_probe`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_sdio_probe) | SDIO 主机基本测试 | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_atbm_probe`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_atbm_probe) | ATBM6162 SDIO Wi-Fi 模块 bring-up 探测 | 需要 IPRO7 EVB | UART 115200 |
| [`ipro_lp_test`](https://github.com/INTELPRO-INC/IPRO-SDK/tree/IPRO-SDK-V2.4.1/apps/test/ipro_lp_test) | PDS31 进入／退出与 RTC 唤醒测试（`lp` 命令） | IPRO7 EVB；Reef V4（`defconfig_reef`，V2.4.1 起） | UART 115200 |
<!-- END generated: examples-test-apps -->

## 下一步 { #next-steps }

- [构建与烧录流程](../tutorials/build-and-flash.md)：在 Reef 上构建、烧录与打开控制台的完整流程。
- [创建第一个自己的应用](../tutorials/first-own-app.md)：从 Reef 的 `.config` 开始创建新应用。
- [构建系统与配置](../guides/build-system.md)：`DEFCONFIG=`、`BOARD=` 与配置文件。
- [Zephyr RTOS](../guides/zephyr.md)：`zephyr/samples/` 中的 Zephyr 示例（本版本没有 Reef 的 Zephyr 板型）。
