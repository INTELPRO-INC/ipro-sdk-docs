---
title: "版本資訊"
description: IPRO SDK 各正式版本的發行日期、新增內容、未包含項目與已知限制，新版在前。
migrate_from:
  - "changelog.html"
---

# 版本資訊

IPRO SDK 的正式發行紀錄，新版在前；目前版本為 V2.4.1。各版本的下載檔與發行說明在 [GitHub Releases](https://github.com/INTELPRO-INC/IPRO-SDK/releases)；SDK 套件的整體說明見套件根目錄的 `README.md`。Windows 線上安裝程式 Online Setup 的版本也列在此頁（目前為 3.6.0），下載位置是 [ipro-sdk-releases](https://github.com/INTELPRO-INC/ipro-sdk-releases/releases/latest)。

## IPRO-SDK-V2.4.1 { #v2-4-1 }

<span class="ipro-badge">最新版本</span> 發行日期：2026-11-29 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.4.1)

IPRO7／IPRO7AI 與 IPRO6 系列版本：IPRO6 板子之間不經基地台傳資料的 IPRO NOW、IPRO6M EVK 的影像傳輸與量測套件、IPRO6M EVK 板級函式庫、給 IPRO Workbench 用的 802.15.4 封包擷取與字典式 log，以及 IPRO7 安全引擎、USB、shell、低功耗與 IPRO6 Wi-Fi 的修正。共 49 個 FreeRTOS 應用：41 個 IPRO7、8 個 IPRO6 系列。請搭配 IPRO Workbench 0.3.0 與 IntelProCube 0.7.0.1 以上；802.15.4 封包擷取畫面與字典式 log 的解碼由 IPRO Workbench 0.4.0 提供，在本版之後發行。

第一次使用 SDK，照[從 0 開始（懶人包）](../get-started/from-zero.md)一頁做完即可。

| 下載檔 | 大小 | SHA-256 |
|---|---|---|
| `IPRO-SDK-V2.4.1.tar.gz` | 184.8 MB | `c491e0c80599eaaf2d256a2d20a397ced11410472e5fc2f2eb08b7fc0c027df9` |

**新增與變更**

- **IPRO6 系列的 IPRO NOW**：`components/wireless/ipro_now` 讓 IPRO6 板子之間不經基地台、不必連線就能傳資料。station 介面不連線、停在一個頻道上，資料以單播的 802.11 vendor action 訊框傳送，由 MAC 確認與重送；廣播用來找到其他板子。頻寬可選 20、10 或 5 MHz（預設 5 MHz，距離較遠），每個訊框可指定速率，並能掃描頻道、尋找對方所在的頻道。API 在 `include/ipro_now.h`，shell 指令為 `inow …`。
- **IPRO6M EVK 的影像傳輸**：`apps/platform/ipro6m_evk_imagelink`。一塊 EVK 以 OV5640 拍攝、壓成 320×176 MJPEG，經 IPRO NOW 送出；另一塊逐段解碼，直接畫到 ILI9341 LCD。兩塊燒同一份韌體，接收端自動配對最近的相機，重開機後仍記得。`tools/wifi/imagelink` 可在電腦上代替任一塊。
- **IPRO6M EVK 板級函式庫**：`components/board/ipro6m_evk`（ILI9341 面板、30 fps 的 OV5640、JPEG 編碼與解碼到面板、按鍵、LED、eFuse 資訊），C API 與 IPRO7AI EVK 函式庫相同；`ipro6_demo` 新增 `defconfig_ipro6m_evk_lcd`（LCD、相機與 UVC）。
- **IPRO6M EVK 量測套件**：`apps/platform/ipro6m_evk_bench`（iperf 2 的 Wi-Fi 傳輸速率，以及保持在指定的電源狀態）與電腦端工具 `tools/ipro6m_evk_bench`（四項 iperf 測試與 PPK2 功耗量測，並產生報告）。
- **給 IPRO Workbench 的 802.15.4 封包擷取**：`apps/networking/thread/ipro7_154_sniffer`。IPRO7 板子只收不發，把一個頻道（11–26）上的每個幀連同 RSSI、LQI 與時間送到 IPRO Workbench 0.4.0，由它存成 pcapng 並以 Wireshark 開啟。
- **字典式 log**（`CONFIG_IPRO_LOG_DICT`，預設關閉）：`IPRO_LOGx` 的格式字串留在 ELF 裡，板子只送短的二進位紀錄，由 IPRO Workbench 0.4.0 的監看視窗以同一次建置的 ELF 還原成文字。`ipro_ble_remote` 附 `defconfig_dictlog`。

**修正**

- **IPRO7 安全引擎（HAL v1，預設）**：secp256k1 的 ECDSA 簽章用了 P-256 的群階，從來不是有效簽章，摘要長度也被忽略；ECDH 與公鑰結果以 n 而不是 p 取模，對方的點也沒有檢查是否在曲線上（現在會檢查，純量也檢查是否在 [1, n−1]）；TRNG 逾時與全零的區塊被當成亂數回傳（現在會回報錯誤；沒有錯誤回傳值的 `hal_rand()` 與 `hal_sec_get_random_word()` 則讓系統停止）；模冪運算遇到滿長度的指數（例如每一把 RSA 私鑰）會卡住，也可能帶到上一次運算的殘值；SHA 引擎的錯誤被回報成成功，長度為零的 update 被拒絕；IV 不是 96 位元的 GCM 可能因快取回寫而失去金鑰。
- **IPRO7 USB**：接收 FIFO 溢位時會以線速重送舊資料；CDC-ECM 的接收路徑可能溢位；拔除（detach）確實生效；USB 主控台在持續輸出下不再停止回應。
- **Shell**：輸入緩衝區加鎖，USB 主控台不再重放輸入、餓死較低優先權的工作；`shell_init_with_task()` 只啟動一次 shell（原本有四個應用啟動兩次）。
- **IPRO7 低功耗與驅動**：GPIO20–41 的 PDS 喚醒從未觸發；HBN 腳位喚醒（快速開機）對 GPIO10–17 用錯了腳位對照；Reef 的 SW5 按鍵在 HBN 喚醒後不再卡住；新選項 `CONFIG_BOARD_CLK_32K_XTAL` 讓沿用共用板級標頭、但實際有 32.768 kHz 晶體的板子告訴 BLE 控制器改用晶體睡眠。PWM 中斷回呼裝錯一格；eFuse capcode API 讀與寫的位元不同；`hal_auadc_amic_init()` 忽略要求的增益。`ipro7_reg.svd` 依 2026-05-15 的暫存器表重新產生。
- **ipro_pdm_mic_demo**：USB 音訊的工作移出 USB 中斷；聲紋模型在 PSRAM 錄音環形緩衝區占用記憶體之前載入。
- **IPRO6／IPRO6S**：DHCP 在 802.1X 連接埠授權前就開始（WPA2-Enterprise）；收到超過一個緩衝區長度的訊框會洩漏那個緩衝區，直到收不到資料；GPIO 設定可能讓腳位停在 set/clear 模式；USB 裝置回報了類別從未排入的零長度封包；相機時脈除以零；使用相機的 ROM 驅動建置無法連結；`GLB_Set_DBI_CLK()` 與 MJPEG 的時脈閘沒有作用；啟動堆疊可能與 boot2 參數區重疊；讀不到 SLT 測試機燒入的 eFuse MAC；`ipro6_demo` 的 UVC 範例改走 IPRO6 的 USB 路徑後可以建置；`iperf -a` 能停止沒有人連線的 TCP 伺服器，UDP 用戶端只為真正送出的資料包編號。
- **Windows**：SDK 可以在 Windows 上建置並與板子通訊。

**應用**

- 共 49 個：41 個 IPRO7、8 個 IPRO6 系列。相較 V2.4.0，新增 `ipro7_154_sniffer`、`ipro6m_evk_imagelink`、`ipro6m_evk_bench`。
- 從 V2.4.0 升級：解開新套件，重新建置應用。IPRO6S 應用一定要重新建置，因為 Wi-Fi 函式庫已變更。`sec_ecdsa_get_public_key()`、`sec_ecdh_get_public_key()` 與 `sec_ecdh_get_encrypt_key()` 的輸出參數 `pRx`／`pRy` 不再是 `const`。

發行前的驗證：套件自身的建置檢查（每個 FreeRTOS 應用、14 組 IPRO6 系列 defconfig，含影像傳輸、量測套件與 `defconfig_ipro6m_evk_lcd`，以及 Zephyr 範例矩陣與 `twister --build-only`）全部通過；從全新解開的套件逐一重建每個應用隨附的所有設定，48 個應用、84 組設定全部建置成功（`ipro_agora_sentino` 需先取得 AOSL，未列入）；新程式的主機端測試全部通過；紅線掃描 0 個錯誤。板上測試在開發期間進行，不是用這次的套件：802.15.4 封包擷取與字典式 log 在 IPRO7AI Reef V4 上，安全引擎的修正以 `ipro_unit_test` 在 Reef V4 上（189 項、0 項失敗），影像傳輸在兩塊 IPRO6M EVK 之間經 IPRO NOW，量測套件在 IPRO6M EVK 上。

## IPRO-SDK-V2.4.0 { #v2-4-0 }

發行日期：2026-11-19 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.4.0)

IPRO7／IPRO7AI 與 IPRO6S 版本：FreeRTOS 的 OpenThread 與 IPRO6S 的 Thread Border Router、IPRO6S 的經典藍牙（BR/EDR），以及 IPRO6S Wi-Fi 與 iperf 的修正。共 46 個 FreeRTOS 應用：40 個 IPRO7、6 個 IPRO6S。燒錄請使用 IntelProCube 0.7.0.1 以上。

| 下載檔 | 大小 | SHA-256 |
|---|---|---|
| `IPRO-SDK-V2.4.0.tar.gz` | 177.2 MB | `4a848f60a9c67c3b49658672d27def40d5315cfe9bb646eaa852c360c3ffc982` |

**新增與變更**

- **IPRO6S 的 Thread Border Router**：`apps/networking/thread/ipro6s_thread_border_router` 把 Thread 1.4 網路接到 Wi-Fi 網路。IPRO6S 執行 OpenThread 主機（FTD），經 Spinel UART 使用外接的無線電協同處理器（RCP），提供 Border Routing（OMR 與 on-link 前綴、路由通告）、mDNS／DNS-SD、SRP 伺服器與 Advertising Proxy、DNS-SD Discovery Proxy、Border Agent 與 Backbone Router。Wi-Fi 設定檔與 Thread 網路存在 Flash 中，重新開機後自動恢復。`defconfig_evk` 是 IPRO6S EVK 的設定，Wi-Fi 與 Thread 都從主控台設定。見 [Thread Border Router](../guides/thread-matter.md#border-router)。
- **IPRO7AI Reef EVK V4.0 的兩個 Thread 應用**（`defconfig_reef`）：`ipro7_uart_rcp` 是 Border Router 的 802.15.4 無線電（OpenThread RCP，UART1 在 J_IO 第 13／15 腳）；`ipro_thread_ftd_cli` 是附 OpenThread CLI 的 Thread router／end device。IPRO6S Border Router 的 README 逐步說明三塊板子的設定：接線、燒錄、Wi-Fi、加入網路，以及從電腦經 Border Router 連到 Thread 裝置。
- **套件內含 FreeRTOS 用的 OpenThread**：OpenThread（BSD-3）與它的 FreeRTOS 移植以原始碼放在 `components/wireless/thread`；IPRO7 的 802.15.4 MAC 為預編譯函式庫（`components/wireless/ieee802154/lib/libieee802154.a`）。
- **IPRO6S 的經典藍牙（BR/EDR）**：IPRO6S 的藍牙控制器（LE 5.4 + BR/EDR）以預編譯函式庫提供（`libipro_ble_controller_ipro6s_link<N>_br[_release].a`），搭配與 IPRO7 相同的 Zephyr 4.4 Host。兩個 IPRO6S EVK 範例（`defconfig_evk`）：
    - `apps/bluetooth/classic/ipro6s_bt_spp`：給手機或電腦連線的 Serial Port Profile 回送伺服器，在主控台以 `spp send` 傳送文字；
    - `apps/bluetooth/classic/ipro6s_bt_a2dp_sink`：藍牙喇叭。A2DP sink，SBC 解碼後經 I2S（GPIO0／1／3）輸出給外接 DAC；AVRCP 播放／暫停／下一首／上一首與曲名。

    兩者都使用 Secure Simple Pairing，配對資料存在 Flash。見 [BLE 開發](../guides/ble.md#ipro6s-btdm)。

**修正**

- **IPRO6S Wi-Fi**：與基地台關聯時，station 收到不是它在等待的訊框確認，關聯可能停住；MAC 標頭跨越傳送緩衝區 16 KB 邊界的訊框會送錯；一項重置檢查以有號差值計算時間，可能誤報連線中斷。Wi-Fi MAC 的 assertion 現在會先在 UART0 印出檔名與行號再停止。
- **IPRO6S 的 iperf**：中止的 TCP 工作階段會把連線釋放兩次；UDP 用戶端遇到傳送錯誤時不再停止，而是等待後重試，結束時回報錯誤次數。

**應用**

- 共 46 個：40 個 IPRO7、6 個 IPRO6S。相較 V2.3.1，新增 `ipro6s_thread_border_router`、`ipro7_uart_rcp`、`ipro_thread_ftd_cli`、`ipro6s_bt_spp`、`ipro6s_bt_a2dp_sink`。
- `ipro6_fmac` 不再隨附 `defconfig_ipro6_fmac_ap`：套件沒有它的 Wi-Fi 函式庫，V2.2.x 到 V2.3.1 也無法建置。
- 從 V2.3.x 升級：解開新套件，重新建置應用。IPRO6S 應用一定要重新建置，因為 Wi-Fi 函式庫已變更。

發行前的驗證：套件自身的建置檢查（39 個 FreeRTOS 應用、11 組 IPRO6S defconfig、Zephyr 範例矩陣與 `twister --build-only`）全部通過；從全新解開的套件逐一重建每個應用隨附的所有設定，45 個應用、70 組設定全部建置成功（`ipro_agora_sentino` 需先取得 AOSL，未列入）；紅線掃描 0 個錯誤。新增的 Thread 與經典藍牙範例，以及重新編譯的 IPRO6S 藍牙控制器函式庫，這一版只經建置驗證，尚未在板子上執行。

## IPRO-SDK-V2.3.1 { #v2-3-1 }

發行日期：2026-11-14 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.3.1)

V2.3.0 的修正版，應用與 V2.3.0 相同，共 41 個 FreeRTOS 應用。下載檔為 `IPRO-SDK-V2.3.1.tar.gz`，SHA-256 見 Release 頁面。[V2.3.0](#v2-3-0) 的其餘說明（包括已知問題）同樣適用於 V2.3.1。

**新增與變更**

- **IPRO6S 應用的 OTA**：`apps/platform/ipro6_demo` 新增設定 `defconfig_ipro6_lpwifi_ota`：`defconfig_ipro6_lpwifi` 的 Wi-Fi station 加上 OTA 元件，以及主控台 UART（UART0，GPIO28／29）上的 `ota_uart` 指令。以 boot2 與 IntelProCube 本身的 2 MB 分割表燒錄（IntelProCube 0.7.0.1 以上：`chips/ipro6/partition/partition_cfg_2M.toml`，FW slot A 1200 KB、slot B 736 KB）；之後的 OTA 套件寫入 FW slot B，由 boot2 安裝。`tools/create_ota.py` 以 `--hw-ver IPRO6_M_V1.0` 產生 IPRO6 套件；`components/sys/ipro_ota/README.md` 有 IPRO6 一節。IPRO Workbench 0.3.0 可以產生並傳送這些套件。

**修正**

- **IPRO6S 定時 PDS 睡眠的喚醒原因**：沒有連上基地台時的定時睡眠，喚醒原因原本回報為 `0x0 (UNKNOWN)`，現在是 `0x1 (RTC)`（`ipro6_demo` 的 `lp sleep`、IPRO Workbench 的 Low Power 頁）。

## IPRO-SDK-V2.3.0 { #v2-3-0 }

發行日期：2026-11-13 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.3.0)

IPRO7／IPRO7AI 與 IPRO6S 版本：各種傳輸方式共用的 OTA 元件、IPRO7AI Sensor Tag 的開放範例（經板子自己的 USB 燒錄），以及 IPRO6S 的建置時間行。共 41 個 FreeRTOS 應用：38 個 IPRO7、3 個 IPRO6S。請搭配 [IPRO Workbench 0.2.1](https://github.com/INTELPRO-INC/ipro-workbench/releases/tag/v0.2.1)（見 [IPRO Workbench](../workbench/index.md)）與 IntelProCube 0.7.0.1 以上使用。

| 下載檔 | 大小 | SHA-256 |
|---|---|---|
| `IPRO-SDK-V2.3.0.tar.gz` | 163.4 MB | `0f39c1d2551be0aa748bfee6613ec3c8cb5cfa6b1cea310780f9d58ce216574b` |

**新增與變更**

- **OTA 元件** `components/sys/ipro_ota`（`CONFIG_IPRO_OTA`）：各種傳輸方式共用同一套套件檢查。它讀取 512 位元組的 OTA 標頭，在板子切換之前檢查寫入 Flash 的映像 SHA-256，並在寫入每個 Flash 扇區前才抹除它。使用它的傳輸方式有兩種：
    - **經主控台 UART 的 OTA**：shell 指令 `ota_uart <位元組數> [noapply]`（`CONFIG_IPRO_OTA_UART`）。IPRO Workbench 0.2.0 以它把套件傳到板子（OTA 包 → 傳送到板子）。
    - **BLE OTA 服務**（UUID 0xFF60，`CONFIG_IPRO_OTA_BLE`）：原本 `ipro_ble_remote` 的服務，現在在元件中。`ipro_ble_remote`（`defconfig_reef`）拒絕 SHA-256 不符的套件，而且不再先抹除整個暫存區，START 後不到半秒就開始接收（原本約 4 秒）。

    說明在 `components/sys/ipro_ota/README.md`，操作見 [OTA 更新](../guides/ota.md)。
- **`ipro7ai_sensor_tag_demo`**：IPRO7AI Sensor Tag 板的範例，讀取 IMU（ISM330BX：加速度、角速度、溫度）、電量計（CW2015）與按鍵，控制兩顆 LED 與蜂鳴器。它經板子自己的 USB 每秒印出 20 行 `名稱:數值`，IPRO Workbench 0.2.0 的感測器儀表板依應用的 `dashboard.yaml` 排版；shell 指令有 `stream`、`rate`、`led`、`beep`。見[範例](../examples/index.md)。
- **`tools/ipro_dl.py`**：經 boot2 的 USB 下載模式燒錄板子（只用 Python 標準函式庫，macOS 與 Linux）。Sensor Tag 範例以它燒錄；IPRO Workbench 0.2.0 在 macOS 上燒錄到板子自己的 USB 埠時也使用它（0.2.1 起 Workbench 自己實作下載協定，不再需要它）。
- **IPRO6S**：開機時和 IPRO7 一樣印出含建置日期與時間的 `Build:` 行，IPRO Workbench 可以辨識板子上執行的韌體。
- **IPRO6S Wi-Fi**：`wifi_ap_start -b 1 -o 1` 讓 2.4 GHz 基地台在鄰近網路重疊時仍維持 40 MHz 頻道（只用 `-b 1` 時和以前一樣退回 20 MHz）。
- **修正**：使用 DTIM 省電時，若基地台的 beacon 偶爾因鄰近網路而延遲，IPRO6S 會太晚打開接收器而漏收 beacon；現在接收視窗維持在準時的 beacon 上。
- `ipro6_demo` 只隨附它的預編譯函式庫所對應的設定：`defconfig_ipro6_lpwifi` 與 `defconfig_ipro6_lp`。V2.2.x 隨附的 `defconfig_ipro6_lpwifi_ping` 需要 Wi-Fi 函式庫原始碼，已不在套件中。
- 套件 README：IPRO6S 描述為 Wi-Fi。

**應用**

- 共 41 個：38 個 IPRO7、3 個 IPRO6S。相較 V2.2.1，新增 `ipro7ai_sensor_tag_demo`。
- 從 V2.2.x 升級：解開新套件，重新建置應用。

發行前從套件建置並檢查：37 個 FreeRTOS 應用（`ipro_agora_sentino` 需先取得 AOSL）、全部 7 個隨附的 IPRO6S 設定，以及 `ipro7_evb`、`ipro7ai_evk` 的 Zephyr 範例矩陣與 `twister --build-only`。上板：IPRO6S EVK 以 IPRO Workbench 0.2.0 建置 `ipro6_demo`（`defconfig_ipro6_lpwifi`），以 IntelProCube 0.7.0.1 燒錄（`partition_cfg_fw_direct.toml`），開機印出 `Build:` 行並掃描到周圍的基地台；IPRO7AI Reef EVK V4.0 以 IntelProCube 0.7.0.1 燒錄 `ipro7ai_reef_demo`，通過 `reef selftest`；IPRO7AI Sensor Tag 經板子自己的 USB 燒錄 `ipro7ai_sensor_tag_demo`（從主控台與從 boot2 下載模式，分別以 `tools/ipro_dl.py` 與 IPRO Workbench 0.2.0），每秒送出 20 行感測值。

### 已知問題 { #v2-3-0-known-issues }

- [V2.2.0](#v2-2-0-known-issues) 的已知問題與注意事項仍然適用，但 `ipro6_demo/defconfig_ipro6_lpwifi_ping` 已不在套件中；`ipro6_fmac/defconfig_ipro6_fmac_ap` 仍沒有對應的預編譯函式庫。
- **經板子的 USB 燒錄**：IPRO Workbench 0.2.0 只有 macOS 版支援。請改用 IPRO Workbench 0.2.1 以上，Windows 11 也能經板子的 USB 燒錄，見[經開發板的 USB 燒錄](../workbench/flash.md#usb-flash)。

## IPRO-SDK-V2.2.1 { #v2-2-1 }

發行日期：2026-11-10 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.2.1)

V2.2.0 的修正版，應用與 V2.2.0 相同，共 40 個 FreeRTOS 應用。下載檔為 `IPRO-SDK-V2.2.1.tar.gz`，SHA-256 見 Release 頁面。[V2.2.0](#v2-2-0) 的其餘說明（包括已知問題）同樣適用於 V2.2.1。

**修正**

- **IPRO6S soft-AP**：沒有出廠 MAC 位址的晶片（例如 IPRO6S EVK）執行 `wifi_ap_start` 會失敗，而且沒有任何訊息。現在 station 與 AP 每次開機共用同一個隨機位址，AP 只翻轉最低位元。修正在 `ipro6_demo`（`defconfig_ipro6_lpwifi`）與 `ipro6_if_wifi`（`defconfig_ipro6_sdio`、`defconfig_ipro6_usb`）的預建 `libipro_os_adapter.a`。操作步驟見 [IPRO6S](../hardware/chips/ipro6s.md#flashing)。
- **`ipro_ble_remote` 的 `make_reef_ota.sh`**：使用 IntelProCube 資料夾裡最新的 boot2（0.7.0.1 為 v0.6.0），或 `IPRO_BOOT2` 指定的檔案，不必再先修改腳本。
- **套件 README**：改為從 GitHub 下載 IntelProCube 0.7.0.1，附下載與檢查碼步驟，並加上 IPRO6S EVK 的燒錄指令（`--chip-variant IPRO6S`、`partition_cfg_fw_direct.toml`）。
- **Zephyr**：`zephyr/subsys/net/ipro_wifi/net_al_zephyr.c` 改為配合套件內 lwIP 移植的 L2 socket 介面；IPRO6S 在 Zephyr 下仍未支援。

發行前從套件建置並檢查：36 個 IPRO7 FreeRTOS 應用、7 個 IPRO6S 設定與 Zephyr 範例。上板：IPRO6S EVK 掃描正常，soft-AP 可讓電腦連上並取得 DHCP 位址（分別在 macOS 與 Windows 上建置與燒錄）；IPRO7AI Reef EVK 通過 `reef selftest`。

### 已知問題 { #v2-2-1-known-issues }

- **IPRO Workbench 0.1.0 與 IPRO6S**：Workbench 燒錄 IPRO6S 映像時沒有帶入 IPRO6S 的分割表，板子無法開機。請改用 IPRO Workbench 0.1.1 以上（見 [IPRO6S EVK](../workbench/flash.md#ipro6s)），或依 [IPRO6S](../hardware/chips/ipro6s.md#flashing) 以 IntelProCube 命令列燒錄。

## IPRO-SDK-V2.2.0 { #v2-2-0 }

發行日期：2026-11-03 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.2.0)

IPRO7／IPRO7AI 與 IPRO6S 雙晶片版本，取代 V2.1.0。共 40 個 FreeRTOS 應用：37 個 IPRO7、3 個 IPRO6S。下載檔為 `IPRO-SDK-V2.2.0.tar.gz`，SHA-256 見 Release 頁面。

**新增與變更**

- **IPRO6S 應用回到套件**：`ipro6_demo`（Wi-Fi station／soft-AP，DTIM 低功耗）、`ipro6_if_wifi`（經 SDIO 或 USB 給主機用的 Wi-Fi 橋接）與 `ipro6_fmac`（FullMAC 韌體與其 Flash 載入程式）。Wi-Fi MAC、共存與 RF 函式庫依每個隨附的 `defconfig_*` 各自預編譯，每個設定連結為它建置的函式庫。Reef 的 FIN Wi-Fi 卡韌體即 `ipro6_if_wifi` 的 `defconfig_ipro6_sdio`，見 [IPRO6S](../hardware/chips/ipro6s.md)。
- **新應用 `ipro_reef_teach`**：IPRO7AI Reef EVK 上的 Edge AI 韌體，內含三個 Teach 工具：`image`（USB 相機與分類器）、`voice`（辨識誰在說話）與 `sensor`（任何感測器）。開機時選定一個模式，每個模式有自己的 USB 識別，由 IPRO AI Studio 操作；也可用 `tools/teach_web/` 在瀏覽器中做影像 Teach。IPRO AI Studio 可從 [GitHub](https://github.com/INTELPRO-INC/ipro-ai-studio/releases/latest) 下載。
- **IPRO Edge AI 平台 V2.0**（`components/ai`）：執行環境、每個工具一個槽位的模型儲存區、輸入來源、前處理與應用框架；NPU 等待設有上限，逾時會重置該區塊並進入安全的故障狀態；Edge AI 韌體會啟用 AON 看門狗（進入下載模式時關閉）。修正 CPU 層圖讀取超出最後一筆層記錄的問題。
- **整晶片重置**：`hal_reboot_full()` 經 AON 看門狗重置整顆晶片，包含 always-on 電源域；啟用 `CONFIG_APP_WATCHDOG` 時，`platform_init()` 從開機一開始就啟動看門狗。`ipro_reef_teach` 以它切換工具，修正 Reef 接著相機時，從 `image` 模式切出後下一次開機可能停住直到重置的問題。
- **新應用 `ipro7_jpeg_decode`**：以軟體（TJpgDec）把 JPEG 解碼為 RGB565／RGB888，含格式檢查，並可解碼沒有 Huffman 表的相機 MJPEG 影格；IPRO7 的 MJPEG 硬體只能編碼。Reef 使用 `defconfig_reef`，主控台 921600 baud。
- **`ipro7ai_reef_demo`**：`mic usb` 讓 Reef 成為 USB 麥克風（16 kHz，由 PDM 時脈轉換取樣率）；`mic sdrec` 把錄音存成 SD 卡上的 WAV 檔。
- **`build_freertos.sh`**：`flash` 依設定檔自動選 `--chip-variant`（Reef 與 IPRO7AI EVK 為 `IPRO7AI`），可用 `-c` 或 `IPRO_CHIP_VARIANT` 覆寫；`-P` 或 `IPRO_FLASH_PT` 指定分割表；`flash` 送出的 `reboot_dl`、`monitor` 與 `test` 都使用應用自己的主控台鮑率。見[工具命令列](tools.md#build-cli)。
- **BLE 控制器**：IPRO7 的 16 個預編譯函式庫以本版原始碼重新建置；標頭檔宣告的 `ipro_ble_ctlr_heap_watermarks()` 與 `ipro_ble_ctlr_link_diag_start()` 現在可以連結使用。
- **USB 裝置**：修正 RX FIFO 溢位、反初始化時中斷連線、CDC-ECM 封包框架，USB 主控台可穩定連上。**lwIP**：在中斷中呼叫 `sys_mbox_trypost` 時改走 FromISR 路徑。Opus 改以自己的 `arch.h` 建置。
- **BSP**：只用 BLE 的應用可使用關閉 PLL 的系統時脈；`CONFIG_OCRAM_NORET_SCRATCH_ONLY` 讓 RAM 狀態留在 PDS 保留的 64 KB 內；`hal_lp_enter_fastboot()` 進入 HBN；安全引擎 HAL v2，含 PSA 加速器驅動。
- 範例應用不再內建任何網路帳號或密碼。

**應用**

- 共 40 個：37 個 IPRO7、3 個 IPRO6S。相較 V2.1.0，新增 `ipro_reef_teach`、`ipro7_jpeg_decode`、`ipro6_demo`、`ipro6_if_wifi`、`ipro6_fmac`；V2.1.0 的語者辨識應用改名為 `ipro_speaker_recog`。
- 9 個應用附 IPRO7AI Reef EVK 的設定，清單與建置命令見[常見問題](faq.md#reef-apps)與 [IPRO7AI Reef EVK](../hardware/boards/reef-evk.md#examples)。

發行前以套件內容重新建置並檢查：36 個 IPRO7 FreeRTOS 應用（`ipro_agora_sentino` 需先取得 AOSL 核心）、IPRO6S 的 7 個設定，以及 `ipro7_evb`、`ipro7ai_evk` 的 Zephyr 範例。

**未包含**

- IntelProCube 燒錄工具：從 [GitHub](https://github.com/INTELPRO-INC/ipro-cube/releases) 下載 0.7.0.1，見[準備開發環境](../get-started/environment.md#intelprocube)。
- RISC-V 工具鏈：請洽 INTELPRO。
- IPRO AI Studio（含模型轉換）：從 [GitHub](https://github.com/INTELPRO-INC/ipro-ai-studio/releases/latest) 下載。
- IPRO6S 的 BLE 控制器函式庫與 BLE／BR/EDR 應用；IPRO6S 應用只有 Wi-Fi。
- Matter；FreeRTOS 應用的 Thread（Thread 只在 Zephyr 下提供）。
- 晶片上除錯（OpenOCD／GDB）的設定、當機傾印的主機端工具、板級自動測試腳本、`menuconfig`。
- Zephyr：沒有 Reef 的板型；不支援 IPRO6S；沒有低功耗模式，也沒有顯示、相機、音訊編解碼、USB、SD 主機、乙太網路與 NPU 驅動。
- `ipro_agora_sentino` 需要的 AOSL 核心與 Sentino 裝置三元組：AOSL 從 GitHub 取得，步驟見該應用的 README。

### 已知問題與注意事項 { #v2-2-0-known-issues }

- **Reef 板級設定檔的註解**：`bsp/board/ipro7/ipro7ai_reef_board_config.h` 的註解描述的是前一版（V3.0）載板的擴充排針與跳線；腳位定義與 V4.0 相同。V4.0 的排針、開關與跳線以本站的 [IPRO7AI Reef EVK](../hardware/boards/reef-evk.md) 為準。
- **兩個 IPRO6S 設定檔沒有對應的預編譯函式庫**：`ipro6_demo/defconfig_ipro6_lpwifi_ping` 與 `ipro6_fmac/defconfig_ipro6_fmac_ap` 隨附在套件中，但沒有設定 `CONFIG_WIRELESS_LIB_VARIANT`，不在發行前檢查的設定之列。請使用 [IPRO6S](../hardware/chips/ipro6s.md) 頁列出的設定檔。
- **`ipro_le_audio_headset`**：應用 README 的狀態欄標示音訊輸出（render）目前停用、媒體串流尚未驗證；依賴音訊輸出前請先看 README 的狀態說明。
- **`ipro_throughput_test` 的文件**：README 與 `OPERATION_MANUAL.md` 提到的示範應用、Android App 與控制器建置選項（例如 `CONFIG_BTBLECONTROLLER_LIB`、`link8`）不在本版中；建置與燒錄請依 README 的 Build／Flash 段落與 [BLE 吞吐量測試](../tutorials/ble-throughput.md)。
- **當機後的等待**：`ipro7ai_reef_demo` 與 `ipro_reef_teach` 設了 `CONFIG_EXCEPTION_DUMP=y`，當機後會重複印出 `==DUMP_READY:2000000==` 等待未隨附的主機端工具；存下診斷後按 SW2 重置，或把它設為 `n`。見[當機分析](debugging.md#crash-analysis)。
- **`build_freertos.sh` 只燒錄 IPRO7**：它固定傳 `--chipname ipro7`，也無法傳 `--boot2`、`--mfg`；IPRO6S 映像、`ipro_ble_remote` 的 OTA 版本與 `ipro_reef_teach` 請直接使用 IntelProCube。
- **README 中提到但未隨附的項目**：部分元件與應用的 README 提到不在本版中的應用、工具或文件（例如板子使用手冊與 Edge AI 程式設計指南）。文件可向 INTELPRO 索取，見[文件下載](../documents/index.md)。

## Online Setup 3.6.0 { #tools-3-6-0 }

發行日期：2026-11-04 ・ [下載安裝程式](https://github.com/INTELPRO-INC/ipro-sdk-releases/releases/tag/v3.6.0)

Windows 線上安裝程式。安裝 SDK V2.2.0 時修正它在 Windows 上的建置問題：辨識 IPRO 工具鏈（原本以 `/dev/null` 試編，Windows 上一律改用標準 GCC 旗標與非 DSP 版預編譯庫）、CMake 4 搭配 Ninja 時的建置訊息，以及序列埠主控台；並加入 PowerShell 版的 `build_freertos.ps1`。SDK only 與 Full 安裝出相同的 SDK：SDK 一律依搭配的工具鏈準備。SDK 與工具鏈可以加到既有環境，已安裝的檔案不覆蓋。工具鏈仍為 GCC 13.1.1、Extension 維持 3.3.0。操作見 [Windows 安裝與 VS Code](../get-started/windows.md)。

## IPRO-SDK-V2.1.0 { #v2-1-0 }

發行日期：2026-10-16 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.1.0)

新增 Zephyr RTOS 支援；FreeRTOS 應用以 IPRO7 為目標，共 35 個。

**新增與變更**

- **Zephyr RTOS**：SDK 同時是 Zephyr v4.4.0 模組（`zephyr/module.yml`、`west.yml`），支援 `ipro7_evb` 與 `ipro7ai_evk`：GPIO、UART、SPI、I2C、PWM、ADC、DAC、計時器與 RTC、看門狗、Flash、DMA、亂數產生器、I2S／PDM 等驅動，Bluetooth LE（Zephyr Host 搭配 IPRO BLE 控制器預編譯函式庫）、IEEE 802.15.4 與 OpenThread，以 sysbuild 建置的 MCUboot，以及經 BLE 的映像上傳（MCUmgr SMP）。從 `tools/zephyr/bootstrap.sh` 開始，見 [Zephyr RTOS](../guides/zephyr.md)。
- RF 驅動與 IEEE 802.15.4 MAC 以 Zephyr 用的預編譯函式庫提供（`components/wireless/rf/ipro7_rf/lib/zephyr/`、`components/wireless/ieee802154/lib/zephyr/`）。
- **新應用 `ipro_agora_sentino`**：在 IPRO7AI Reef EVK 上的 Sentino 雲端 AI 語音對話：BLE 配網、經 IPRO6S FIN 卡連 Wi-Fi、MQTT 與 Agora RTC。隨附 Agora RTC SDK 預編譯函式庫與 AOSL 的 IPRO7 移植；AOSL 核心、由 Sentino 平台配發的裝置三元組與 FIN 卡韌體需另行取得，方法見該應用的 README。
- **IPRO7AI Reef EVK 晶體微調**：Reef 建置預設把 RF 晶體 capcode 設為 95，於開機與每次 RF 初始化時套用（`CONFIG_IPRO7_XTAL_CAPCODE`，應用設定中明確指定的值優先）；預編譯的 RF 與 IEEE 802.15.4 函式庫會採用應用的設定值。Zephyr 在 Reef 上請設定 `CONFIG_SOC_IPRO7_XTAL_CAPCODE=95`。
- **工具**：新增 `tools/serial_monitor.py`（`--timeout 0` 持續監看到 Ctrl-C，Linux 也可使用高鮑率）與 `tools/zephyr/`。`build_freertos.sh` 與 Zephyr 腳本的序列埠取自 `-p`／`IPRO_SERIAL_PORT`，未指定時自動使用唯一的 USB 序列埠；燒錄工具取自 `IPRO_FLASH_TOOL` 或 `PATH`。
- IPRO BLE 控制器的 16 個 IPRO7 預編譯函式庫已更新。

**應用**

- 共 35 個 FreeRTOS 應用。相較 V2.0.9，新增 `ipro_agora_sentino`。
- 相較 V2.0.1，新增 7 個：`ipro7ai_reef_demo`、`ipro7ai_evk_launcher`、`ipro7ai_evk_person_detect`、`ipro7ai_evk_rps`、`ipro7_uvc_cam`、`ipro_ai_link`、`ipro_agora_sentino`；IPRO6S 的 3 個應用（`ipro6_btdm_phyrf`、`ipro6_demo`、`ipro6_if_wifi`）不再提供。

**未包含**

- IPRO6S 的應用、BLE 控制器函式庫與 `ipro6_rf`：套件 README 仍提到 IPRO6S，但本版沒有對應內容；當時 IPRO6S 開發請使用 V2.0.1；V2.2.0 起 IPRO6S 應用回到套件，見 [IPRO6S](../hardware/chips/ipro6s.md)。
- IPRO6S 端的 Wi-Fi 韌體（含 Reef 的 FIN 卡），請洽 INTELPRO。
- Matter；FreeRTOS 應用的 Thread（Thread 只在 Zephyr 下提供）；模型轉換工具。
- IntelProCube 燒錄工具與 RISC-V 工具鏈，需另行取得。

**已知限制**

- `ipro_ble_remote/defconfig_lowpower` 會改為從原始碼建置 BLE 控制器，無法以本套件建置。
- `build_freertos.sh flash` 不傳 `--chip-variant` 與 `--pt`，`monitor` 固定 115200 baud；IPRO7AI 板子與 921600 baud 的應用請直接使用工具。V2.2.0 已改善，見 [IPRO-SDK-V2.2.0](#v2-2-0)。
- Zephyr 尚無低功耗模式，也沒有顯示、相機、音訊編解碼、USB、SD 主機、乙太網路與 NPU 驅動；沒有 IPRO7AI Reef EVK 的板級定義。

發行時的建置與上板驗證紀錄見 GitHub Release 頁面。

## IPRO-SDK-V2.0.9 { #v2-0-9 }

發行日期：2026-10-15 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.0.9)

V2.1.0 之前的 IPRO7 版本，共 34 個應用，不含 Zephyr。

- 新增 IPRO7AI Reef EVK 開箱韌體 `ipro7ai_reef_demo`：LED、按鍵、喇叭與耳機、麥克風、SD 卡與 OV5640／OV2640 相機；`defconfig_wifi_ipro6s` 經 IPRO6S FIN 卡提供 Wi-Fi 與 RTSP 相機串流。
- 新增 IPRO7AI EVK 應用 `ipro7ai_evk_launcher`、`ipro7ai_evk_rps`、`ipro7ai_evk_person_detect`，建立在新的 EVK 板級函式庫 `components/board/ipro7ai_evk` 上。
- 新增 `ipro7_uvc_cam`（USB UVC 相機）與 `ipro_ai_link`（IPRO AI Studio 的上板執行）。
- AI 函式庫 `libai.a` 可從 SD 卡載入模型；預編譯函式庫不含建置機器的路徑。
- 只含 IPRO7 應用；IPRO6S 開發請使用 V2.0.1。

## Online Setup 3.5.0 { #tools-3-5-0 }

發行日期：2026-09-10 ・ [下載安裝程式](https://github.com/INTELPRO-INC/ipro-sdk-releases/releases/tag/v3.5.0)

每次執行時自動辨識 IPRO-SDK 的正式 SDK Release，支援 `.tar.gz` SDK 壓縮檔，並在完整安裝時為舊版 Windows linker 準備預編譯庫。

## IPRO-SDK-V2.0.1 { #v2-0-1 }

發行日期：2026-09-09 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.0.1)

延續 V2.0 的 IPRO6S 支援及 31 個應用專案，修正長時間 BLE 音訊傳輸。

- 修正連續傳輸時 Bluetooth Host queue 發布的原子性問題。
- PDM 邏輯錄音最長 4 小時，PSRAM ring 保留 240 秒，每 30 秒自動分段傳輸；Android 在分段間維持高連線優先權。
- PDM 改用 `link2` 控制器、單連線 Host 與 2M PHY，提供 EVB／EVK 配置與 Android 配套原始碼。
- 包含 IPRO6S Wi-Fi／BR/EDR 範例、SDIO 雙端韌體、NPU／TFLM 範例及 `.inm`／`.tflite` 模型。
- 包含 `ipro_unit_test` 與 Linux x86-64 CMake；1.2.1 的 `serial_monitor.py` 與 `PREBUILT-ARCHIVES-STRIPPED.txt` 不在此包。

正式發行紀錄記載 31/31 應用建置成功，並以 Pixel 7a 與 IPRO7AI 完成五分鐘錄音：十個 960,000 位元組的區塊、無掉包或序號缺口、ring 覆寫成功，穩態傳輸為 84.2–91.2 KB/s。數值對應該測試組合，不代表所有板子與手機皆有相同結果。

## Online Installer 3.4.0 { #tools-3-4-0 }

[下載安裝程式](https://github.com/INTELPRO-INC/ipro-sdk-releases/releases/tag/v3.4.0)

新增動態公開清單、獨立套件版本、完整安裝的相容性選擇，以及快取離線安裝。Extension 維持 3.3.0。此版只會安裝清單中登錄的 SDK（stable 為 1.2.1）；要安裝 SDK V2.2.0 請使用 3.6.0，見 [Windows 安裝與 VS Code](../get-started/windows.md)。

## 開發工具：Windows 安裝包／Extension 3.3.0 { #tools-3-3-0 }

安裝包與 Extension 獨立計版，此版對應 SDK V1.2.1。Windows 安裝精靈提供 Full、Extension only 與 SDK only 三種模式；Extension 新增從 VSIX、SDK ZIP／資料夾與 Git 快照更新元件的入口，並延續控制中心與 Windows 內建序列埠監看。操作見 [Windows 安裝與 VS Code](../get-started/windows.md) 與 [VS Code Extension](../guides/vscode.md)。

## IPRO-IPRO7-SDK-V1.2.1 { #v1-2-1 }

發行日期：2026-09-08 ・ [GitHub Release](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/v1.2.1)

- Zephyr 4.4 Host 位於 `ipro_bt_host`；IPRO BLE 控制器（預編譯函式庫）位於 `ipro_ble_controller`。
- 16 個控制器預編譯函式庫：4 種 ACL 配置 × 2 種功能配置 × debug／release；不含控制器原始碼。
- 包含 IPRO7 端 `ipronet_host`、`sdiowifi` 元件與 `ipro7_sdio_wifi` 範例；相容的 IPRO6S 韌體需另行取得。
- AI 推論以 `components/ai/lib/libai.a` 與標頭提供，未隨附 `.blai` 模型檔。
- 隨附 `tools/serial_monitor.py`；燒錄工具、板級測試腳本、當機解析工具與 OpenOCD 設定需另行取得。
- 依 `PREBUILT-ARCHIVES-STRIPPED.txt`，AI、ISP、RF、LC3 與低功耗框架函式庫已移除除錯資訊，以相容 binutils 2.41 之前的連結器；無法在這些函式庫內做原始碼層級單步執行。

| 應用 | 路徑 | 說明 |
|---|---|---|
| `ipro_ble_remote` | `apps/bluetooth/ble/ipro_ble_remote/` | GATT 服務、影像傳輸與 OTA |
| `ipro_ble_transparent` | `apps/bluetooth/ble/ipro_ble_transparent/` | UART／BLE 透明傳輸 |
| `ipro_throughput_test` | `apps/bluetooth/ble/ipro_throughput_test/` | BLE 雙向吞吐量測試 |
| `ipro_ble_hid_keyboard` | `apps/bluetooth/ble/ipro_ble_hid_keyboard/` | HID over GATT 鍵盤 |
| `ipro_le_audio_headset` | `apps/bluetooth/le_audio/ipro_le_audio_headset/` | LE Audio 耳機，DAC／USB 音訊輸出配置 |
| `ipro_pdm_mic_demo` | `apps/multimedia/ipro_pdm_mic_demo/` | PDM 麥克風擷取、BLE 傳輸與 LC3 壓縮 |
| `ipro7_demo` | `apps/platform/ipro7_demo/` | 周邊、影像、音訊與乙太網路示範 |
| `ipro7_sdio_wifi` | `apps/platform/ipro7_sdio_wifi/` | IPRO7 SDIO 主機，搭配 IPRO6S 作為 Wi-Fi 無線電 |
| `ipro7ai_evk_demo` | `apps/platform/ipro7ai_evk_demo/` | IPRO7AI EVK 顯示、相機、音訊與 AI／BLE 配置 |

V1.0.1 的獨立影像擷取、BIS source／sink、雲端音訊閘道與語音助理應用未包含於此版。

## IPROREL-IPRO7-V1.0.1 { #v1-0-1 }

發行日期：2026-03-13 ・ 平台：IPRO7（RISC-V RV32IMAFC）

IPRO7 完整 SDK 交付包，整合平台、BLE、ISP 與 LE Audio，含 9 個參考應用、以 Zephyr 為基礎的 BLE Host、預編譯 linkN 控制器函式庫與統一建置系統。

| 分類 | 應用 | 說明 |
|---|---|---|
| bluetooth/ble | `ipro_ble_remote` | GATT 服務示範（LED、Button、UART、OTA、影像傳輸） |
| bluetooth/ble | `ipro_ble_transparent` | BLE 透明資料傳輸，含 AT 指令介面 |
| bluetooth/ble | `ipro_ble_img_capture` | 影像擷取與 BLE 影像上傳服務（含 OTA） |
| bluetooth/ble | `ipro_throughput_test` | 雙向 BLE 吞吐量測試（2M PHY + DLE） |
| bluetooth/le_audio | `ipro_le_audio_headset` | GAF／BAP 單播與廣播耳機（LC3） |
| bluetooth/le_audio | `ipro_le_audio_bis_source` | Auracast 相容 BIS 廣播音源 |
| bluetooth/le_audio | `ipro_le_audio_bis_sink` | BIS 廣播接收端（BASE 解析與音訊重取樣） |
| multimedia | `ipro_agora_sentino` | Agora RTC 雲端音訊串流閘道（經乙太網路／USB NCM 連網） |
| platform | `ipro7_demo` | IPRO7 平台周邊功能示範 |

- BLE 協定堆疊：以 Zephyr 為基礎的 Host（GAP、GATT、L2CAP、SMP、ISO、LE Audio）；IPRO BLE 控制器預編譯函式庫，含標準 BLE（`link1_periph`、`link1`–`link8`）、LE Audio（`link1_leaudio`、`link2_leaudio`）、BLE 5.4 + LE Audio（`link1_leaudio_53_54`、`link2_leaudio_53_54`、`link4_leaudio_53_54`）與 BLE 5.3／5.4（`link1_53`、`link1_54`、`link2_54`）等變體。
- 預編譯函式庫：`isp_algorithm`（ISP 影像處理）、`ipro7_rf`（RF 驅動）、`liblc3`（LC3 編解碼）、`lp_framework`（低功耗框架）。
- 已知限制：不含 BLE 控制器原始碼，僅提供 linkN 預編譯變體；不支援 `CONFIG_BLE_FORCE_SOURCE_BUILD`。

## IPRO-BLE-SDK-V0.0.1 { #v0-0-1 }

發行日期：2026-02-12 ・ 平台：IPRO7（RISC-V RV32IMAFC）

IPRO BLE SDK 首次正式發行，提供 BLE 5.4 與 LE Audio 開發環境，含 10 個應用、以 Zephyr 為基礎的 BLE Host、預編譯控制器函式庫與統一建置系統。

- BLE 應用：BLE Remote（GATT 服務示範）、Throughput Test（雙向吞吐量測試）、HID Keyboard（HOGP 鍵盤）、Transparent Data（透明傳輸與 AT 指令）。
- LE Audio 應用：LE Audio Headset（GAF／BAP 單播與廣播耳機）、BIS Broadcast Source（Auracast 相容廣播音源）、BIS Broadcast Sink（BASE 解析與重取樣）、Walkie-Talkie（以 BIS 實作的按鍵通話）。
- ESL 應用：ESL Tag（符合 Bluetooth ESL Profile 的電子標籤）、ESL Gateway（管理 ESL 標籤的存取點）。
- BLE 協定堆疊：IPRO BLE 控制器預編譯函式庫（linkN 變體，本版新增 `link2_54`）、預編譯 RF 驅動（`ipro7_rf`）與 LC3 編解碼（`liblc3`）；移除舊的 btprofile 元件，應用統一使用 Zephyr `bt_*` API。
- 建置系統：統一建置命令 `./build_freertos.sh <app> build flash monitor`、自動偵測 vendor 與標準 GCC 工具鏈、Kconfig 設定系統。
- 系統需求：RISC-V 工具鏈 `/opt/toolchain/riscv_ipro7/`、CMake 3.19 以上、Ninja、Python 3.8 以上。
- 已知限制：不含控制器原始碼；`ipro_blecontroller_test`（UART HCI 模式）因需要控制器原始碼而未包含；不支援 `CONFIG_BLE_FORCE_SOURCE_BUILD`。
