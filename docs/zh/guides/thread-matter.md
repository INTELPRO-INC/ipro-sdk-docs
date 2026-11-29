---
title: "Thread 與 Matter"
description: 本版的 Thread 與 Matter：IPRO6S 的 Thread Border Router 與 Reef V4 的 Thread 應用（FreeRTOS）、IPRO7 EVB 上以 Zephyr RTOS 執行的 OpenThread、整合前要確認的事項，以及 Matter 規劃
migrate_from:
  - "matter-thread.html"
not_migrated:
  - "matter-thread.html#npu-embedding-stream"
---

# Thread 與 Matter

Thread 在 FreeRTOS 與 Zephyr RTOS 下都有。FreeRTOS 下，SDK 隨附 OpenThread 原始碼與 IPRO7 的 IEEE 802.15.4 MAC 預編譯函式庫：IPRO6S 執行 Thread Border Router，把 Thread 網路接到 Wi-Fi 網路；IPRO7AI Reef EVK V4.0 執行它的無線電協同處理器（RCP）與 Thread 裝置。Zephyr RTOS 下，由 Zephyr 的 OpenThread 搭配 SDK 的 802.15.4 驅動提供。本版沒有 Matter 協定堆疊。

!!! abstract "重點"
    - **Thread（FreeRTOS）**：OpenThread（Thread 1.4）原始碼在 `components/wireless/thread`。`ipro6s_thread_border_router`（IPRO6S EVK，`defconfig_evk`）、`ipro7_uart_rcp` 與 `ipro_thread_ftd_cli`（Reef V4，`defconfig_reef`）組成完整的 Border Router 環境。
    - **Thread Border Router**：IPRO6S 執行 OpenThread 主機，經 UART（Spinel）使用 Reef V4 上的 RCP，經 Wi-Fi 連到 IP 網路；Wi-Fi 與 Thread 從主控台設定。這是參考設計，不是通過 Thread 認證的產品。
    - **Thread（Zephyr RTOS）**：範例板卡為 `ipro7_evb`。給 Zephyr OpenThread shell 範例用的設定片段在 `zephyr/samples/ieee802154_shell/`。
    - **Matter**：未包含於 V2.4.1，沒有 Matter 協定堆疊、應用或建置命令。請洽 INTELPRO。
    - 本頁內容不代表此版本已通過 Thread 或 Matter 認證。

## 交付狀態 { #overview }

| 項目 | 本版 |
|---|---|
| Matter 協定堆疊與應用 | 未包含 |
| Thread（OpenThread） | FreeRTOS：IPRO6S（Border Router 主機）與 IPRO7（Reef V4 上的 RCP 與 Thread 裝置）；Zephyr RTOS：範例板卡 `ipro7_evb` |
| Thread Border Router | `ipro6s_thread_border_router`：IPRO6S EVK 搭配 Reef V4（RCP），以 Wi-Fi 為骨幹網路；參考設計，未經 Thread 認證 |
| IEEE 802.15.4 無線電 | IPRO7：FreeRTOS 使用預編譯的 MAC 函式庫（`components/wireless/ieee802154/lib/libieee802154.a`）；Zephyr 驅動搭配預編譯的 MAC 與 RF 函式庫 |
| BLE（可用於配網） | FreeRTOS 與 Zephyr 皆可用，但未與 Matter 整合 |

## Thread Border Router（IPRO6S，FreeRTOS） { #border-router }

IPRO6S 執行 OpenThread 主機（Thread 1.4，FTD）與 Wi-Fi station。第一塊 Reef V4 執行 OpenThread RCP，是 Border Router 的 802.15.4 無線電，經 UART 以 Spinel 協定連接；第二塊 Reef V4 執行 Thread 裝置，讓每一步都能在桌上確認。

```mermaid
flowchart LR
  PC["電腦"] --- AP["Wi-Fi 基地台"]
  AP -- "Wi-Fi" --- BR["IPRO6S EVK<br/>ipro6s_thread_border_router"]
  BR -- "UART（Spinel）" --- RCP["Reef V4 #1<br/>ipro7_uart_rcp"]
  RCP -. "Thread" .- DEV["Reef V4 #2<br/>ipro_thread_ftd_cli"]
```

| 板子 | 應用 | 設定 | 角色 |
|---|---|---|---|
| IPRO6S EVK（V1.0 或 V2 板） | [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md) | `defconfig_evk` | Border Router：OpenThread 主機、Wi-Fi station、Border Routing、mDNS／SRP、Border Agent |
| Reef V4 #1 | [`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md) | `defconfig_reef` | RCP：Border Router 的 802.15.4 無線電 |
| Reef V4 #2 | [`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md) | `defconfig_reef` | Thread 裝置：router／end device，OpenThread CLI |

另外需要：每塊板子一條主控台線（IPRO Debug Probe 或 3.3 V USB 轉 UART 線）、3 條母對母杜邦線、一台 2.4 GHz 的 WPA2-Personal 基地台（電腦連上同一個網路），以及 IntelProCube 0.7.0.1 以上（下文以 `<ICUBE>` 表示）。Reef V4 #1 的 microSD 卡座保持空著：RCP 的 UART 腳位也是卡座的電源開關與卡片偵測腳。

### 接線 { #br-wiring }

IPRO6S 的 UART1，1,000,000 baud、8N1、無流量控制，TX 接 RX：

| 訊號 | IPRO6S EVK V1.0 板（H1） | IPRO6S EVK V2 板（J_GPIO） | Reef V4 #1（J_IO） |
|---|---|---|---|
| BR TX → RCP RX | 第 3 腳（GPIO1） | 第 11 腳（GPIO1） | 第 15 腳（GPIO15） |
| BR RX ← RCP TX | 第 1 腳（GPIO0） | 第 10 腳（GPIO0） | 第 13 腳（GPIO14） |
| GND | 第 2 腳 | 第 2 腳 | 第 14 腳 |

主控台依各板使用手冊連接：EVK 的 J_UART、每塊 Reef 的 U6。

### 建置、燒錄與連線 { #br-setup }

<div class="ipro-steps" markdown>

1. **建置三個應用**：在 SDK 根目錄執行

    ```bash
    make -C apps/networking/thread/ipro6s_thread_border_router DEFCONFIG=defconfig_evk
    make -C apps/networking/thread/ipro7_uart_rcp DEFCONFIG=defconfig_reef
    make -C apps/networking/thread/ipro_thread_ftd_cli DEFCONFIG=defconfig_reef
    ```

    每次建置最後印出連結器的記憶體用量表，接著 `Built target`。映像分別在 `ipro6s_thread_border_router/build_evk/build_out/ipro6s_thread_border_router_IPRO6.bin`（約 1.5 MB）、`ipro7_uart_rcp/build_reef/build_out/ipro7_uart_rcp_IPRO7.bin` 與 `ipro_thread_ftd_cli/build_reef/build_out/ipro_thread_ftd_cli_IPRO7.bin`（都在 `apps/networking/thread/` 下）。

2. **燒錄兩塊 Reef**：讓 Reef 進入下載模式（按住 SW1 BOOT、按一下 SW2 RESET、放開 SW1），在 `<ICUBE>` 執行（Linux 為 `./ipro_iot_tool_linux`）

    ```bash
    ./ipro_iot_tool_macos --chipname ipro7 --chip-variant IPRO7AI \
        --port /dev/cu.usbserial-XXXX --baudrate 921600 \
        --pt chips/ipro7/partition/partition_cfg_2M.toml \
        --firmware <SDK>/apps/networking/thread/ipro7_uart_rcp/build_reef/build_out/ipro7_uart_rcp_IPRO7.bin
    ```

    Reef V4 #2 改用 `ipro_thread_ftd_cli` 的映像。工具即使失敗也以 0 結束，輸出最後出現 `[All Success]` 才算成功。

3. **燒錄 IPRO6S EVK**：使用 IPRO Debug Probe 名稱以 `02` 結尾的 UART 埠，工具經探針讓晶片進入下載模式

    ```bash
    ./ipro_iot_tool_macos --chipname ipro6 --chip-variant IPRO6S \
        --port /dev/cu.usbmodemXXXX02 --baudrate 2000000 \
        --pt chips/ipro6/partition/partition_cfg_fw_direct.toml \
        --firmware <SDK>/apps/networking/thread/ipro6s_thread_border_router/build_evk/build_out/ipro6s_thread_border_router_IPRO6.bin
    ```

    輸出最後出現 `[All Success]`。Wi-Fi 設定檔與 Thread 網路存在 Flash 位址 0x1F8000（韌體分割區之外），重新燒錄 Border Router 映像不會清除它們。

4. **啟動三塊板子**：以 115200 baud 開啟三個主控台。按 Reef V4 #1 的 SW2，印出

    ```text
    IPRO7 OpenThread UART RCP: UART1 TX=GPIO14 RX=GPIO15 @ 1000000
    ```

    之後 RCP 不再印出任何訊息。按 Reef V4 #2 的 SW2，印出 `IPRO Thread FTD CLI Application` 與 `THREAD_DSET: applying compiled-in defaults (first boot)`，它以頻道 15 建立網路 `IPRO-Thread`；幾秒後 `ot state` 回應 `leader`。EVK 在燒錄後已由工具重置（之後要重新啟動時按它的 RESET）；幾秒內 Border Router 找到 RCP：

    ```text
    IPRO6S RCP host ready, Thread version 5
    ```

    版本 5 即 Thread 1.4。

5. **連上 Wi-Fi 並儲存**：在 Border Router 的主控台輸入

    ```text
    ipro /> wifi_sta_connect <SSID> <密碼>
    ipro /> br_wifi_save
    ```

    第一行幾秒後印出 `Backhaul: Wi-Fi address acquired`；`br_wifi_save` 印出 `Save result=0 (0=stored)`，重新開機後會自動重新連線。設定檔以未加密方式儲存，`br_wifi_clear` 刪除它。

6. **加入 Thread 網路**：輸入與 Thread 裝置相同的網路參數。以下是 `ipro_thread_ftd_cli` 內建的示範值，只用於桌上測試；`<extended PAN ID>` 換成 `dead00beef00cafe`，`<network key>` 換成 `00112233445566778899aabbccddeeff`。 <!-- redline-ignore: commit-hash -->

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

    每個指令回應 `Done`。Border Router 先以 `child` 加入，約兩分鐘內 `ot state` 變成 `router`（或 `leader`）。

7. **確認 Border Routing**：

    ```text
    ipro /> ot br state
    running
    Done
    ipro /> ot br omrprefix
    Local: fd5a:3d1b:9e2c:1::/64
    ```

    前綴由 Border Router 產生，每次都不同。Thread 裝置以這個 OMR 前綴的位址讓 Wi-Fi 網路連到它。

8. **從電腦 ping Thread 裝置**：在 Reef V4 #2 輸入 `ot ipaddr`，找出以 OMR 前綴開頭的位址，再在連上同一個 Wi-Fi 網路的電腦上執行

    ```bash
    ping6 -c 5 <OMR 位址>      # macOS
    ping -6 -c 5 <OMR 位址>    # Linux
    ```

    應收到五個回應。macOS 會自行加入路由；Linux 要先執行 `sudo sysctl -w net.ipv6.conf.wlan0.accept_ra_rt_info_max_plen=64`（`wlan0` 換成 Wi-Fi 介面），再等最多一分鐘的下一次路由通告。在 Border Router 輸入 `reboot`，它會以儲存的設定檔重新連上 Wi-Fi 並恢復 Thread 網路（`Backhaul: Thread resume result=0`）。

</div>

| 症狀 | 原因 | 處理 |
|---|---|---|
| `IPRO6S BR up without Thread: RCP failure (rcp_status)` | Border Router 沒收到 Spinel 回應 | 檢查 TX→RX 交叉與 GND；Reef V4 #1 執行 `defconfig_reef` 建置的 `ipro7_uart_rcp`、已印出啟動訊息、沒有插 microSD 卡；先重置 Reef V4 #1，再重置 Border Router |
| `ot state` 一直是 `detached` | 網路參數不同，或 Thread 裝置沒有執行 | 在兩塊板子比對 `ot dataset active`：頻道、PAN ID、extended PAN ID 與 network key 必須相同 |
| Border Router ping 得到，電腦 ping 不到 | 電腦沒有 OMR 前綴的路由 | macOS：等下一次路由通告，或關閉再開啟 Wi-Fi；Linux：上面的 `accept_ra_rt_info_max_plen` 設定；確認基地台沒有擋掉 Wi-Fi 用戶端之間的 IPv6 multicast |

完整步驟、主控台指令與設定選項見 [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md)、[`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md) 與 [`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md)。

## 802.15.4 封包擷取 { #sniffer }

V2.4.1 起，`apps/networking/thread/ipro7_154_sniffer` 把一塊 IPRO7 板子變成 802.15.4 封包擷取器：它只收不發（關閉自動 ACK、混雜模式），所以不會干擾正在聽的網路；每個收到的幀連同頻道、RSSI、LQI 與時間戳記，經主控台 UART 以二進位紀錄送到電腦。FCS 錯誤的幀預設也保留，由 Wireshark 標示。

<div class="ipro-steps" markdown>

1. **建置**：`make -C apps/networking/thread/ipro7_154_sniffer`，映像在 `build/build_out/ipro7_154_sniffer_IPRO7.bin`。

2. **燒錄**：和其他應用相同；在 Reef V4 上以 `--chip-variant IPRO7AI` 與 IntelProCube 的 `partition_cfg_2M.toml` 燒錄。

3. **主控台是 2,000,000 baud**（`CONFIG_PLATFORM_UART_BAUDRATE`），以 115200 開啟只會看到亂碼。

4. **擷取**：IPRO Workbench 0.4.0 的 **IPRO → 802.15.4 Packet Capture (Wireshark)…** 選探棒的 UART 埠與頻道，按 **Start Capture**、**Stop**；檔案存成 `~/IPRO/captures/802154-ch<N>-<日期>-<時間>.pcapng`，有安裝 Wireshark 時直接開啟。IPRO Workbench 0.4.0 在 SDK V2.4.1 之後發行；在那之前，擷取的串流格式（同步碼 `A5 15`、CRC-16/CCITT-FALSE）見應用的 README，可以自己寫讀取程式。

</div>

| 主控台指令 | 作用 |
|---|---|
| `sniff start [11-26]` | 開始擷取（可同時指定頻道） |
| `sniff stop` | 停止，關閉接收器 |
| `sniff ch <11-26>` | 換頻道，擷取中也可以 |
| `sniff status` | 印出狀態 |
| `sniff badfcs on\|off` | 是否保留 FCS 錯誤的幀（預設 on） |

## OpenThread（Zephyr RTOS） { #openthread }

```mermaid
flowchart TB
  A["OpenThread<br/>（Zephyr 模組）"] --> B["Zephyr IEEE 802.15.4 驅動<br/>zephyr/drivers/ieee802154"]
  B --> C["802.15.4 MAC 與 RF 預編譯函式庫<br/>lib/zephyr/"]
  C --> D["IPRO7 無線電"]
```

RF 驅動與 802.15.4 MAC 以預編譯函式庫連結（`components/wireless/rf/ipro7_rf/lib/zephyr/`、`components/wireless/ieee802154/lib/zephyr/`）。OpenThread 是 `west.yml` 允許清單中的 Zephyr 模組。

SDK 為 Zephyr 本身的 `samples/net/openthread/shell` 提供設定片段：

| 檔案（`zephyr/samples/ieee802154_shell/`） | 內容 |
|---|---|
| `ot.conf` | Thread 1.4、OpenThread CLI 的 ping、CSL 需要的無線電時間戳記與定時傳送、堆疊大小，以及 RF 晶振微調 |
| `csl.conf` | 疊加在 `ot.conf` 上：CSL 接收端（sleepy end device）、CSL 週期與逾時，以及驅動的封包追蹤 |
| `app.overlay` | 啟用 `ieee802154` 節點，並設為預設的 802.15.4 裝置 |

```ini title="zephyr/samples/ieee802154_shell/ot.conf（節錄）"
CONFIG_OPENTHREAD_THREAD_VERSION_1_4=y
CONFIG_OPENTHREAD_PING_SENDER=y
CONFIG_NET_PKT_TIMESTAMP=y
CONFIG_NET_PKT_TXTIME=y
CONFIG_SOC_IPRO7_XTAL_CAPCODE=165
```

```ini title="zephyr/samples/ieee802154_shell/csl.conf（節錄）"
CONFIG_OPENTHREAD_CSL_RECEIVER=y
CONFIG_IEEE802154_IPRO_OT_CSL_PERIOD_US=500000
CONFIG_IEEE802154_IPRO_OT_CSL_TIMEOUT_S=20
```

!!! warning "RF 晶振微調值依板子而定"
    `ot.conf` 中的 `CONFIG_SOC_IPRO7_XTAL_CAPCODE=165` 是在 IPRO7 EVB 上量得的。換到其他板子時，請以 `ipro154 xtal` 與 `ipro154 cfo` 量測後設定自己的值：頻率誤差太大會影響與其他 Thread 裝置的連線。

## 在 IPRO7 EVB 上試用 { #reference-apps }

Zephyr 的 Thread 範例需要 IPRO7 EVB；Reef V4 上的 Thread 見 [Thread Border Router](#border-router)。在 IPRO7 EVB 上：

<div class="ipro-steps" markdown>

1. **建立工作區**：依 [Zephyr RTOS](zephyr.md#workspace) 執行 `tools/zephyr/bootstrap.sh` 與 `source zephyr-workspace/env.sh`。

2. **建置 OpenThread shell**（在 `zephyr-workspace/` 執行；`<SDK>` 是 SDK 根目錄的絕對路徑）

    ```bash
    west build -b ipro7_evb zephyr/samples/net/openthread/shell -d build/ot -- \
        -DEXTRA_CONF_FILE=<SDK>/zephyr/samples/ieee802154_shell/ot.conf \
        -DEXTRA_DTC_OVERLAY_FILE=<SDK>/zephyr/samples/ieee802154_shell/app.overlay
    ```

    要試 CSL 接收端時，把 `csl.conf` 也加進 `EXTRA_CONF_FILE`。

3. **燒錄**：`west flash -d build/ot`；沒有探針時加上 `-- --boot shell` 或 `-- --boot manual`（見 [Zephyr RTOS](zephyr.md)）。

4. **使用**：以 `../tools/zephyr/monitor.sh --port /dev/cu.usbserial-XXXX`（2,000,000 baud）開啟主控台，用 `ot` 指令操作 OpenThread CLI。建立或加入網路需要另一個 Thread 裝置或 Border Router。

</div>

只想測試 802.15.4 封包收發時，建置 SDK 的 `ieee802154_shell` 範例（Zephyr 的 IEEE 802.15.4 與網路 shell）：

```bash
west build -b ipro7_evb ../zephyr/samples/ieee802154_shell -d build/154
```

驅動另外提供 `ipro154` 除錯指令：

| 指令 | 用途 |
|---|---|
| `ipro154 stats` | 驅動與 HAL 的計數器 |
| `ipro154 clk` | 無線電時脈與 kernel 時脈的比率 |
| `ipro154 cfo` | 各發送端的頻率偏移、SFD 相關值與 RSSI |
| `ipro154 xtal` | RF 晶振微調值 |
| `ipro154 crc` | 把 CRC 錯誤的封包計入 HAL 計數器 |
| `ipro154 trace` | HAL 封包追蹤（`on`／`off`／`clear`／`dump`） |

`tools/zephyr/csl_pcap.py` 可分析 802.15.4 sniffer 擷取檔中的 CSL 時序。

## 整合前需確認的事項 { #configuration }

- **RTOS**：FreeRTOS 應用使用 `components/wireless/thread` 的 OpenThread，從最接近的隨附應用開始：IPRO7 Thread 裝置用 `ipro_thread_ftd_cli`、RCP 用 `ipro7_uart_rcp`、IPRO6S Border Router 用 `ipro6s_thread_border_router`。Zephyr RTOS 使用 Zephyr 的 OpenThread；產品若還需要低功耗、相機、USB 或 NPU，先確認它們在 Zephyr 下的狀態（[Zephyr RTOS](zephyr.md)）。
- **板卡**：本版的 Zephyr 板卡是 IPRO7 EVB 與 IPRO7AI EVK；產品板需要自己的板卡定義。
- **低功耗**：本版 Zephyr 不會讓 SoC 進入 PDS 或 HBN。`csl.conf` 展示的是 CSL 時序行為，不代表裝置能達到睡眠等級的電流。
- **RF 晶振**：每一種板子設計都要設定並驗證 `CONFIG_SOC_IPRO7_XTAL_CAPCODE`。
- **Border Router 與配網**：`ipro6s_thread_border_router` 是參考設計，未經 Thread 認證；本版設定從主控台輸入 Wi-Fi 與 Thread 網路參數，Wi-Fi 設定檔以未加密方式存在 Flash。`ipro_thread_ftd_cli` 內建的 network key 是公開的示範值，只能用於桌上測試。請規劃網路憑證如何配發，以及如何安全儲存。
- **資源**：確認 flash 與 RAM 預算、永久儲存、熵來源（`CONFIG_ENTROPY_GENERATOR`）與更新路徑（MCUboot，見 [OTA 更新](ota.md)）。
- **驗證順序**：先驗證板子驅動、無線連線、IP 傳輸與安全儲存，再進行協定整合、配網、重開機後的復原與互通性。

## Matter 規劃 { #matter-architecture }

Matter 是 IP 層的應用協定，可跑在 Wi-Fi、乙太網路或 Thread 上，並以 BLE 配網。本版各種傳輸都有對應元件：FreeRTOS 下經 IPRO6S 的 Wi-Fi 與乙太網路（[網路](networking.md)）、FreeRTOS 與 Zephyr 下的 Thread（FreeRTOS 另有 IPRO6S 的 Border Router）、兩者皆有的 BLE；但沒有 Matter 協定堆疊、配網流程、裝置認證憑證或 Matter OTA。具備傳輸元件不等於完成 Matter 整合。Matter 的規劃與時程請洽 INTELPRO。

## 相關文件 { #related }

- [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md)、[`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md)、[`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md)：Border Router 環境三個應用的完整說明。
- [IPRO6S](../hardware/chips/ipro6s.md)：IPRO6S 的應用、設定與燒錄。
- [Zephyr RTOS](zephyr.md)：工作區、燒錄、功能與限制。
- [網路](networking.md)：lwIP、Reef 經 IPRO6S FIN 卡的 Wi-Fi、乙太網路。
- [BLE 開發](ble.md)：BLE host 與控制器。
