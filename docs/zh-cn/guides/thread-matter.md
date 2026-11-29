---
title: "Thread 与 Matter"
description: 本版本的 Thread 与 Matter：IPRO6S 的 Thread Border Router 与 Reef V4 的 Thread 应用（FreeRTOS）、在 IPRO7 EVB 上以 Zephyr RTOS 运行的 OpenThread、集成前需确认的事项，以及 Matter 规划
migrate_from:
  - "matter-thread.html"
not_migrated:
  - "matter-thread.html#npu-embedding-stream"
---

# Thread 与 Matter

Thread 在 FreeRTOS 与 Zephyr RTOS 下都可用。FreeRTOS 下，SDK 附带 OpenThread 源代码与 IPRO7 的 IEEE 802.15.4 MAC 预编译库：IPRO6S 运行 Thread Border Router，把 Thread 网络连接到 Wi-Fi 网络；IPRO7AI Reef EVK V4.0 运行它的无线电协处理器（RCP）与 Thread 设备。Zephyr RTOS 下，由 Zephyr 的 OpenThread 配合 SDK 的 802.15.4 驱动提供。本版本没有 Matter 协议栈。

!!! abstract "要点"
    - **Thread（FreeRTOS）**：OpenThread（Thread 1.4）源代码在 `components/wireless/thread`。`ipro6s_thread_border_router`（IPRO6S EVK，`defconfig_evk`）、`ipro7_uart_rcp` 与 `ipro_thread_ftd_cli`（Reef V4，`defconfig_reef`）组成完整的 Border Router 环境。
    - **Thread Border Router**：IPRO6S 运行 OpenThread 主机，经 UART（Spinel）使用 Reef V4 上的 RCP，经 Wi-Fi 连接 IP 网络；Wi-Fi 与 Thread 在控制台中设置。这是参考设计，不是通过 Thread 认证的产品。
    - **Thread（Zephyr RTOS）**：示例开发板为 `ipro7_evb`。供 Zephyr OpenThread shell 示例使用的配置片段在 `zephyr/samples/ieee802154_shell/` 中。
    - **Matter**：未包含在 V2.4.1 中，没有 Matter 协议栈、应用或构建命令。请联系 INTELPRO。
    - 本页内容不代表此版本已通过 Thread 或 Matter 认证。

## 交付状态 { #overview }

| 项目 | 本版本 |
|---|---|
| Matter 协议栈与应用 | 未包含 |
| Thread（OpenThread） | FreeRTOS：IPRO6S（Border Router 主机）与 IPRO7（Reef V4 上的 RCP 与 Thread 设备）；Zephyr RTOS：示例开发板 `ipro7_evb` |
| Thread Border Router | `ipro6s_thread_border_router`：IPRO6S EVK 配合 Reef V4（RCP），以 Wi-Fi 为骨干网络；参考设计，未经 Thread 认证 |
| IEEE 802.15.4 无线电 | IPRO7：FreeRTOS 使用预编译的 MAC 库（`components/wireless/ieee802154/lib/libieee802154.a`）；Zephyr 驱动配合预编译的 MAC 与 RF 库 |
| BLE（可用于配网） | FreeRTOS 与 Zephyr 均可用，但未与 Matter 集成 |

## Thread Border Router（IPRO6S，FreeRTOS） { #border-router }

IPRO6S 运行 OpenThread 主机（Thread 1.4，FTD）与 Wi-Fi station。第一块 Reef V4 运行 OpenThread RCP，作为 Border Router 的 802.15.4 无线电，经 UART 以 Spinel 协议连接；第二块 Reef V4 运行 Thread 设备，方便在桌面上逐步确认。

```mermaid
flowchart LR
  PC["电脑"] --- AP["Wi-Fi 接入点"]
  AP -- "Wi-Fi" --- BR["IPRO6S EVK<br/>ipro6s_thread_border_router"]
  BR -- "UART（Spinel）" --- RCP["Reef V4 #1<br/>ipro7_uart_rcp"]
  RCP -. "Thread" .- DEV["Reef V4 #2<br/>ipro_thread_ftd_cli"]
```

| 开发板 | 应用 | 配置 | 角色 |
|---|---|---|---|
| IPRO6S EVK（V1.0 或 V2 板） | [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md) | `defconfig_evk` | Border Router：OpenThread 主机、Wi-Fi station、Border Routing、mDNS／SRP、Border Agent |
| Reef V4 #1 | [`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md) | `defconfig_reef` | RCP：Border Router 的 802.15.4 无线电 |
| Reef V4 #2 | [`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md) | `defconfig_reef` | Thread 设备：router／end device，OpenThread CLI |

另外需要：每块开发板一条控制台线（IPRO Debug Probe 或 3.3 V USB 转串口线）、3 根母对母杜邦线、一台 2.4 GHz 的 WPA2-Personal 接入点（电脑连接同一个网络），以及 IntelProCube 0.7.0.1 及以上版本（下文写作 `<ICUBE>`）。Reef V4 #1 的 microSD 卡座保持空置：RCP 的 UART 引脚也是卡座的电源开关与卡检测引脚。

### 接线 { #br-wiring }

IPRO6S 的 UART1，1,000,000 波特、8N1、无流控，TX 接 RX：

| 信号 | IPRO6S EVK V1.0 板（H1） | IPRO6S EVK V2 板（J_GPIO） | Reef V4 #1（J_IO） |
|---|---|---|---|
| BR TX → RCP RX | 第 3 脚（GPIO1） | 第 11 脚（GPIO1） | 第 15 脚（GPIO15） |
| BR RX ← RCP TX | 第 1 脚（GPIO0） | 第 10 脚（GPIO0） | 第 13 脚（GPIO14） |
| GND | 第 2 脚 | 第 2 脚 | 第 14 脚 |

控制台按各开发板的用户手册连接：EVK 的 J_UART、每块 Reef 的 U6。

### 构建、烧录与连接 { #br-setup }

<div class="ipro-steps" markdown>

1. **构建三个应用**：在 SDK 根目录执行

    ```bash
    make -C apps/networking/thread/ipro6s_thread_border_router DEFCONFIG=defconfig_evk
    make -C apps/networking/thread/ipro7_uart_rcp DEFCONFIG=defconfig_reef
    make -C apps/networking/thread/ipro_thread_ftd_cli DEFCONFIG=defconfig_reef
    ```

    每次构建最后打印链接器的内存用量表，接着是 `Built target`。镜像分别在 `ipro6s_thread_border_router/build_evk/build_out/ipro6s_thread_border_router_IPRO6.bin`（约 1.5 MB）、`ipro7_uart_rcp/build_reef/build_out/ipro7_uart_rcp_IPRO7.bin` 与 `ipro_thread_ftd_cli/build_reef/build_out/ipro_thread_ftd_cli_IPRO7.bin`（都在 `apps/networking/thread/` 下）。

2. **烧录两块 Reef**：让 Reef 进入下载模式（按住 SW1 BOOT、按一下 SW2 RESET、松开 SW1），在 `<ICUBE>` 中执行（Linux 为 `./ipro_iot_tool_linux`）

    ```bash
    ./ipro_iot_tool_macos --chipname ipro7 --chip-variant IPRO7AI \
        --port /dev/cu.usbserial-XXXX --baudrate 921600 \
        --pt chips/ipro7/partition/partition_cfg_2M.toml \
        --firmware <SDK>/apps/networking/thread/ipro7_uart_rcp/build_reef/build_out/ipro7_uart_rcp_IPRO7.bin
    ```

    Reef V4 #2 改用 `ipro_thread_ftd_cli` 的镜像。工具即使失败也以 0 退出，输出最后出现 `[All Success]` 才算成功。

3. **烧录 IPRO6S EVK**：使用 IPRO Debug Probe 名称以 `02` 结尾的 UART 端口，工具通过探针让芯片进入下载模式

    ```bash
    ./ipro_iot_tool_macos --chipname ipro6 --chip-variant IPRO6S \
        --port /dev/cu.usbmodemXXXX02 --baudrate 2000000 \
        --pt chips/ipro6/partition/partition_cfg_fw_direct.toml \
        --firmware <SDK>/apps/networking/thread/ipro6s_thread_border_router/build_evk/build_out/ipro6s_thread_border_router_IPRO6.bin
    ```

    输出最后出现 `[All Success]`。Wi-Fi 配置文件与 Thread 网络保存在 Flash 地址 0x1F8000（固件分区之外），重新烧录 Border Router 镜像不会清除它们。

4. **启动三块开发板**：以 115200 波特打开三个控制台。按 Reef V4 #1 的 SW2，打印

    ```text
    IPRO7 OpenThread UART RCP: UART1 TX=GPIO14 RX=GPIO15 @ 1000000
    ```

    之后 RCP 不再打印任何信息。按 Reef V4 #2 的 SW2，打印 `IPRO Thread FTD CLI Application` 与 `THREAD_DSET: applying compiled-in defaults (first boot)`，它在信道 15 上建立网络 `IPRO-Thread`；几秒后 `ot state` 返回 `leader`。EVK 在烧录后已由工具复位（之后要重新启动时按它的 RESET）；几秒内 Border Router 找到 RCP：

    ```text
    IPRO6S RCP host ready, Thread version 5
    ```

    版本 5 即 Thread 1.4。

5. **连接 Wi-Fi 并保存**：在 Border Router 的控制台输入

    ```text
    ipro /> wifi_sta_connect <SSID> <密码>
    ipro /> br_wifi_save
    ```

    第一行几秒后打印 `Backhaul: Wi-Fi address acquired`；`br_wifi_save` 打印 `Save result=0 (0=stored)`，重启后会自动重新连接。配置文件以未加密方式保存，`br_wifi_clear` 删除它。

6. **加入 Thread 网络**：输入与 Thread 设备相同的网络参数。以下是 `ipro_thread_ftd_cli` 内置的演示值，只用于桌面测试；`<extended PAN ID>` 换成 `dead00beef00cafe`，`<network key>` 换成 `00112233445566778899aabbccddeeff`。 <!-- redline-ignore: commit-hash -->

    ```text
    ipro /> ot dataset init new
    ipro /> ot dataset networkname IPRO-Thread
    ipro /> ot dataset channel 15
    ipro /> ot dataset panid 0x1234
    ipro /> ot dataset extpanid <extended PAN ID>
    ipro /> ot dataset networkkey <network key>
    ipro /> ot dataset meshlocalprefix fd11:1111:2200::
    ipro /> ot dataset commit active
    ipro /> ot ifconfig up
    ipro /> ot thread start
    ```

    每个命令返回 `Done`。Border Router 先以 `child` 加入，约两分钟内 `ot state` 变为 `router`（或 `leader`）。

7. **确认 Border Routing**：

    ```text
    ipro /> ot br state
    running
    Done
    ipro /> ot br omrprefix
    Local: fd5a:3d1b:9e2c:1::/64
    ```

    前缀由 Border Router 生成，每次都不同。Thread 设备通过这个 OMR 前缀中的地址让 Wi-Fi 网络访问到它。

8. **从电脑 ping Thread 设备**：在 Reef V4 #2 输入 `ot ipaddr`，找出以 OMR 前缀开头的地址，再在连接同一个 Wi-Fi 网络的电脑上执行

    ```bash
    ping6 -c 5 <OMR 地址>      # macOS
    ping -6 -c 5 <OMR 地址>    # Linux
    ```

    应收到五个回复。macOS 会自行添加路由；Linux 要先执行 `sudo sysctl -w net.ipv6.conf.wlan0.accept_ra_rt_info_max_plen=64`（`wlan0` 换成 Wi-Fi 接口），再等最多一分钟的下一次路由通告。在 Border Router 输入 `reboot`，它会用保存的配置文件重新连接 Wi-Fi 并恢复 Thread 网络（`Backhaul: Thread resume result=0`）。

</div>

| 现象 | 原因 | 处理 |
|---|---|---|
| `IPRO6S BR up without Thread: RCP failure (rcp_status)` | Border Router 没有收到 Spinel 回复 | 检查 TX→RX 交叉与 GND；Reef V4 #1 运行以 `defconfig_reef` 构建的 `ipro7_uart_rcp`、已打印启动信息、没有插 microSD 卡；先复位 Reef V4 #1，再复位 Border Router |
| `ot state` 一直是 `detached` | 网络参数不同，或 Thread 设备没有运行 | 在两块开发板上比较 `ot dataset active`：信道、PAN ID、extended PAN ID 与 network key 必须相同 |
| Border Router 能 ping 通，电脑 ping 不通 | 电脑没有到 OMR 前缀的路由 | macOS：等待下一次路由通告，或关闭再打开 Wi-Fi；Linux：上面的 `accept_ra_rt_info_max_plen` 设置；确认接入点没有拦截 Wi-Fi 客户端之间的 IPv6 组播 |

完整步骤、控制台命令与配置项见 [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md)、[`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md) 与 [`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md)。

## 802.15.4 抓包 { #sniffer }

V2.4.1 起，`apps/networking/thread/ipro7_154_sniffer` 把一块 IPRO7 开发板变成 802.15.4 抓包器：它只收不发（关闭自动 ACK、混杂模式），因此不会干扰正在监听的网络；每个收到的帧连同信道、RSSI、LQI 与时间戳，经控制台 UART 以二进制记录发送到电脑。FCS 错误的帧默认也保留，由 Wireshark 标注。

<div class="ipro-steps" markdown>

1. **构建**：`make -C apps/networking/thread/ipro7_154_sniffer`，镜像在 `build/build_out/ipro7_154_sniffer_IPRO7.bin`。

2. **烧录**：与其他应用相同；在 Reef V4 上用 `--chip-variant IPRO7AI` 与 IntelProCube 的 `partition_cfg_2M.toml` 烧录。

3. **控制台是 2,000,000 baud**（`CONFIG_PLATFORM_UART_BAUDRATE`），以 115200 打开只会看到乱码。

4. **抓包**：在 IPRO Workbench 0.4.0 的 **IPRO → 802.15.4 Packet Capture (Wireshark)…** 中选择探针的 UART 端口与信道，点击 **Start Capture**、**Stop**；文件保存为 `~/IPRO/captures/802154-ch<N>-<日期>-<时间>.pcapng`，已安装 Wireshark 时直接打开。IPRO Workbench 0.4.0 在 SDK V2.4.1 之后发布；在此之前，抓包数据流的格式（同步码 `A5 15`、CRC-16/CCITT-FALSE）见应用的 README，可以自己编写读取程序。

</div>

| 控制台命令 | 作用 |
|---|---|
| `sniff start [11-26]` | 开始抓包（可同时指定信道） |
| `sniff stop` | 停止，关闭接收器 |
| `sniff ch <11-26>` | 切换信道，抓包过程中也可以 |
| `sniff status` | 打印状态 |
| `sniff badfcs on\|off` | 是否保留 FCS 错误的帧（默认 on） |

## OpenThread（Zephyr RTOS） { #openthread }

```mermaid
flowchart TB
  A["OpenThread<br/>（Zephyr 模块）"] --> B["Zephyr IEEE 802.15.4 驱动<br/>zephyr/drivers/ieee802154"]
  B --> C["802.15.4 MAC 与 RF 预编译库<br/>lib/zephyr/"]
  C --> D["IPRO7 无线电"]
```

RF 驱动与 802.15.4 MAC 以预编译库的形式链接（`components/wireless/rf/ipro7_rf/lib/zephyr/`、`components/wireless/ieee802154/lib/zephyr/`）。OpenThread 是 `west.yml` 允许列表中的 Zephyr 模块。

SDK 为 Zephyr 自带的 `samples/net/openthread/shell` 提供配置片段：

| 文件（`zephyr/samples/ieee802154_shell/`） | 内容 |
|---|---|
| `ot.conf` | Thread 1.4、OpenThread CLI 的 ping、CSL 所需的无线电时间戳与定时发送、栈大小，以及 RF 晶振微调 |
| `csl.conf` | 叠加在 `ot.conf` 之上：CSL 接收端（sleepy end device）、CSL 周期与超时，以及驱动的数据包跟踪 |
| `app.overlay` | 启用 `ieee802154` 节点，并设为默认的 802.15.4 设备 |

```ini title="zephyr/samples/ieee802154_shell/ot.conf（节选）"
CONFIG_OPENTHREAD_THREAD_VERSION_1_4=y
CONFIG_OPENTHREAD_PING_SENDER=y
CONFIG_NET_PKT_TIMESTAMP=y
CONFIG_NET_PKT_TXTIME=y
CONFIG_SOC_IPRO7_XTAL_CAPCODE=165
```

```ini title="zephyr/samples/ieee802154_shell/csl.conf（节选）"
CONFIG_OPENTHREAD_CSL_RECEIVER=y
CONFIG_IEEE802154_IPRO_OT_CSL_PERIOD_US=500000
CONFIG_IEEE802154_IPRO_OT_CSL_TIMEOUT_S=20
```

!!! warning "RF 晶振微调值因板而异"
    `ot.conf` 中的 `CONFIG_SOC_IPRO7_XTAL_CAPCODE=165` 是在 IPRO7 EVB 上测得的。换到其他电路板时，请用 `ipro154 xtal` 与 `ipro154 cfo` 测量后设置自己的值：频率误差过大会影响与其他 Thread 设备的连接。

## 在 IPRO7 EVB 上试用 { #reference-apps }

Zephyr 的 Thread 示例需要 IPRO7 EVB；Reef V4 上的 Thread 见 [Thread Border Router](#border-router)。在 IPRO7 EVB 上：

<div class="ipro-steps" markdown>

1. **创建工作区**：按照 [Zephyr RTOS](zephyr.md#workspace) 执行 `tools/zephyr/bootstrap.sh` 与 `source zephyr-workspace/env.sh`。

2. **构建 OpenThread shell**（在 `zephyr-workspace/` 中执行；`<SDK>` 是 SDK 根目录的绝对路径）

    ```bash
    west build -b ipro7_evb zephyr/samples/net/openthread/shell -d build/ot -- \
        -DEXTRA_CONF_FILE=<SDK>/zephyr/samples/ieee802154_shell/ot.conf \
        -DEXTRA_DTC_OVERLAY_FILE=<SDK>/zephyr/samples/ieee802154_shell/app.overlay
    ```

    要试用 CSL 接收端时，把 `csl.conf` 也加入 `EXTRA_CONF_FILE`。

3. **烧录**：`west flash -d build/ot`；没有探针时加上 `-- --boot shell` 或 `-- --boot manual`（见 [Zephyr RTOS](zephyr.md)）。

4. **使用**：用 `../tools/zephyr/monitor.sh --port /dev/cu.usbserial-XXXX`（2,000,000 baud）打开控制台，用 `ot` 命令操作 OpenThread CLI。创建或加入网络需要另一个 Thread 设备或 Border Router。

</div>

只想测试 802.15.4 数据包收发时，构建 SDK 的 `ieee802154_shell` 示例（Zephyr 的 IEEE 802.15.4 与网络 shell）：

```bash
west build -b ipro7_evb ../zephyr/samples/ieee802154_shell -d build/154
```

驱动另外提供 `ipro154` 调试命令：

| 命令 | 用途 |
|---|---|
| `ipro154 stats` | 驱动与 HAL 的计数器 |
| `ipro154 clk` | 无线电时钟与 kernel 时钟的比率 |
| `ipro154 cfo` | 各发送端的频率偏移、SFD 相关值与 RSSI |
| `ipro154 xtal` | RF 晶振微调值 |
| `ipro154 crc` | 把 CRC 错误的数据包计入 HAL 计数器 |
| `ipro154 trace` | HAL 数据包跟踪（`on`／`off`／`clear`／`dump`） |

`tools/zephyr/csl_pcap.py` 可分析 802.15.4 sniffer 抓包文件中的 CSL 时序。

## 集成前需确认的事项 { #configuration }

- **RTOS**：FreeRTOS 应用使用 `components/wireless/thread` 的 OpenThread，从最接近的附带应用开始：IPRO7 Thread 设备用 `ipro_thread_ftd_cli`、RCP 用 `ipro7_uart_rcp`、IPRO6S Border Router 用 `ipro6s_thread_border_router`。Zephyr RTOS 使用 Zephyr 的 OpenThread；产品如果还需要低功耗、摄像头、USB 或 NPU，先确认它们在 Zephyr 下的状态（[Zephyr RTOS](zephyr.md)）。
- **开发板**：本版本的 Zephyr 开发板是 IPRO7 EVB 与 IPRO7AI EVK；产品板需要自己的开发板定义。
- **低功耗**：本版本的 Zephyr 不会让 SoC 进入 PDS 或 HBN。`csl.conf` 展示的是 CSL 时序行为，不代表设备能达到睡眠级别的电流。
- **RF 晶振**：每一种电路板设计都要设置并验证 `CONFIG_SOC_IPRO7_XTAL_CAPCODE`。
- **Border Router 与配网**：`ipro6s_thread_border_router` 是参考设计，未经 Thread 认证；本版本的配置从控制台输入 Wi-Fi 与 Thread 网络参数，Wi-Fi 配置文件以未加密方式保存在 Flash 中。`ipro_thread_ftd_cli` 内置的 network key 是公开的演示值，只能用于桌面测试。请规划网络凭据如何分发，以及如何安全存储。
- **资源**：确认 flash 与 RAM 预算、持久化存储、熵源（`CONFIG_ENTROPY_GENERATOR`）与更新路径（MCUboot，见 [OTA 更新](ota.md)）。
- **验证顺序**：先验证开发板驱动、无线连接、IP 传输与安全存储，再进行协议集成、配网、重启后的恢复与互操作性验证。

## Matter 规划 { #matter-architecture }

Matter 是 IP 层的应用协议，可运行在 Wi-Fi、以太网或 Thread 上，并通过 BLE 配网。本版本中各种传输都有对应的组件：FreeRTOS 下经 IPRO6S 的 Wi-Fi 与以太网（[网络](networking.md)）、FreeRTOS 与 Zephyr 下的 Thread（FreeRTOS 另有 IPRO6S 的 Border Router）、两者都有的 BLE；但没有 Matter 协议栈、配网流程、设备认证证书或 Matter OTA。具备传输组件不等于完成了 Matter 集成。Matter 的规划与时间表请联系 INTELPRO。

## 相关文档 { #related }

- [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md)、[`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md)、[`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md)：Border Router 环境三个应用的完整说明。
- [IPRO6S](../hardware/chips/ipro6s.md)：IPRO6S 的应用、配置与烧录。
- [Zephyr RTOS](zephyr.md)：工作区、烧录、功能与限制。
- [网络](networking.md)：lwIP、Reef 经 IPRO6S FIN 卡的 Wi-Fi、以太网。
- [BLE 开发](ble.md)：BLE host 与控制器。
