---
title: "リリースノート"
description: IPRO SDK の各正式リリースのリリース日、追加内容、含まれないもの、既知の制限事項を新しい順にまとめています。
migrate_from:
  - "changelog.html"
---

# リリースノート

IPRO SDK の正式リリースを新しい順に掲載しています。現在のリリースは V2.4.1 です。各バージョンのダウンロードとリリースノートは [GitHub Releases](https://github.com/INTELPRO-INC/IPRO-SDK/releases) にあります。SDK パッケージ自体の説明は、パッケージのルートにある `README.md` を参照してください。Windows 用オンラインインストーラー Online Setup もここに掲載しています（現在 3.6.0）。[ipro-sdk-releases](https://github.com/INTELPRO-INC/ipro-sdk-releases/releases/latest) からダウンロードできます。

## IPRO-SDK-V2.4.1 { #v2-4-1 }

<span class="ipro-badge">最新版</span> リリース日：2026-11-29 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.4.1)

IPRO7 / IPRO7AI と IPRO6 シリーズのリリースです。IPRO6 のボード同士がアクセスポイントを介さずにデータを送る IPRO NOW、IPRO6M EVK の画像伝送とベンチキット、IPRO6M EVK のボードライブラリ、IPRO Workbench 向けの 802.15.4 パケットキャプチャと辞書式ログを追加し、IPRO7 のセキュリティエンジン、USB、シェル、低消費電力と IPRO6 の Wi-Fi を修正しました。FreeRTOS アプリケーションは 49 個（IPRO7 用 41 個、IPRO6 シリーズ用 8 個）です。IPRO Workbench 0.3.0 と IntelProCube 0.7.0.1 以降を組み合わせて使ってください。802.15.4 パケットキャプチャの画面と辞書式ログのデコードは IPRO Workbench 0.4.0 が提供します。IPRO Workbench 0.4.0 は本リリースの後にリリースされます。

SDK を初めて使う場合は、[ゼロから始める](../get-started/from-zero.md)の 1 ページを順に進めるだけで済みます。

| ダウンロード | サイズ | SHA-256 |
|---|---|---|
| `IPRO-SDK-V2.4.1.tar.gz` | 184.8 MB | `c491e0c80599eaaf2d256a2d20a397ced11410472e5fc2f2eb08b7fc0c027df9` |

**新機能と変更点**

- **IPRO6 シリーズの IPRO NOW**：`components/wireless/ipro_now` により、IPRO6 のボード同士がアクセスポイントを介さず、接続もせずにデータを送れます。station インターフェースは接続しないまま 1 つのチャネルにとどまり、データはユニキャストの 802.11 vendor action フレームで送られ、MAC が確認応答と再送を行います。ブロードキャストは他のボードを見つけるために使います。帯域幅は 20、10、5 MHz から選べ（デフォルトは 5 MHz で、到達距離が長くなります）、フレームごとにレートを指定でき、チャネルのスキャンや相手のいるチャネルの探索もできます。API は `include/ipro_now.h`、シェルコマンドは `inow …` です。
- **IPRO6M EVK の画像伝送**：`apps/platform/ipro6m_evk_imagelink`。1 枚の EVK が OV5640 で撮影して 320×176 の MJPEG に圧縮し、IPRO NOW で送ります。もう 1 枚は少しずつデコードしながら ILI9341 LCD に直接描画します。2 枚とも同じファームウェアで、受信側は最も近いカメラと自動でペアリングし、再起動後も覚えています。`tools/wifi/imagelink` はコンピューター上でどちらのボードの代わりにもなります。
- **IPRO6M EVK のボードライブラリ**：`components/board/ipro6m_evk`（ILI9341 パネル、30 fps の OV5640、JPEG のエンコードとパネルへのデコード、ボタン、LED、eFuse 情報）。C API は IPRO7AI EVK のライブラリと同じです。`ipro6_demo` に `defconfig_ipro6m_evk_lcd`（LCD、カメラ、UVC）を追加しました。
- **IPRO6M EVK のベンチキット**：`apps/platform/ipro6m_evk_bench`（iperf 2 による Wi-Fi スループットと、指定した電源状態の保持）と、PC 側ツール `tools/ipro6m_evk_bench`（4 つの iperf テストと PPK2 による消費電力測定を行い、レポートを作成）。
- **IPRO Workbench 向けの 802.15.4 パケットキャプチャ**：`apps/networking/thread/ipro7_154_sniffer`。IPRO7 のボードは受信のみを行い、1 つのチャネル（11–26）のすべてのフレームを RSSI、LQI、時刻とともに IPRO Workbench 0.4.0 に送ります。IPRO Workbench 0.4.0 はそれを pcapng に保存し、Wireshark で開きます。
- **辞書式ログ**（`CONFIG_IPRO_LOG_DICT`、デフォルトは無効）：`IPRO_LOGx` のフォーマット文字列は ELF に残り、ボードは短いバイナリレコードだけを送ります。IPRO Workbench 0.4.0 のモニターが、同じビルドの ELF を使ってテキストに復元します。`ipro_ble_remote` に `defconfig_dictlog` が付属します。

**修正**

- **IPRO7 のセキュリティエンジン（HAL v1、デフォルト）**：secp256k1 の ECDSA 署名は P-256 の位数を使っていたため、有効な署名になったことがなく、ダイジェスト長も無視されていました。ECDH と公開鍵の結果は p ではなく n で剰余をとっており、相手の点が曲線上にあるかも検査していませんでした（現在は検査し、スカラーが [1, n−1] にあるかも検査します）。TRNG のタイムアウトとすべてゼロのブロックが乱数として返されていました（現在はエラーを報告します。エラーの戻り値がない `hal_rand()` と `hal_sec_get_random_word()` はシステムを停止させます）。べき剰余演算は、全長の指数（例えばすべての RSA 秘密鍵）で止まってしまい、前回の演算の残りの値を持ち込むこともありました。SHA エンジンのエラーが成功として報告され、長さ 0 の update が拒否されていました。IV が 96 ビットでない GCM では、キャッシュの書き戻しによって鍵が失われることがありました。
- **IPRO7 の USB**：受信 FIFO がオーバーフローすると、古いデータをライン速度で再送していました。CDC-ECM の受信パスがオーバーフローすることがありました。切断（detach）が確実に有効になるようになりました。USB コンソールは、出力が続いても応答しなくなることがなくなりました。
- **シェル**：入力バッファーをロックで保護し、USB コンソールが入力を再生して優先度の低いタスクの実行を妨げることがなくなりました。`shell_init_with_task()` はシェルを 1 回だけ起動します（以前は 4 つのアプリケーションが 2 回起動していました）。
- **IPRO7 の低消費電力とドライバー**：GPIO20–41 による PDS からのウェイクアップが一度も発生していませんでした。HBN のピンウェイクアップ（高速起動）は、GPIO10–17 で誤ったピンの対応表を使っていました。Reef の SW5 ボタンは、HBN からのウェイクアップ後に動かなくなることがなくなりました。新しいオプション `CONFIG_BOARD_CLK_32K_XTAL` により、共通のボードヘッダーを使っていても実際には 32.768 kHz の水晶を搭載しているボードは、水晶を使ってスリープするよう BLE コントローラーに指示できます。PWM の割り込みコールバックが 1 つずれて登録されていました。eFuse の capcode API は、読み出しと書き込みで異なるビットを使っていました。`hal_auadc_amic_init()` は要求されたゲインを無視していました。`ipro7_reg.svd` を 2026-05-15 のレジスター表から再生成しました。
- **ipro_pdm_mic_demo**：USB オーディオの処理を USB 割り込みの外に移しました。声紋モデルは、PSRAM の録音リングバッファーがメモリを占有する前に読み込むようになりました。
- **IPRO6 / IPRO6S**：DHCP が 802.1X のポート認可より前に開始されていました（WPA2-Enterprise）。1 つのバッファーより長いフレームを受信するとそのバッファーがリークし、最後にはデータを受信できなくなっていました。GPIO の設定でピンが set/clear モードのままになることがありました。USB デバイスが、クラスがキューに入れていないゼロ長パケットを報告していました。カメラのクロックでゼロ除算が起きていました。カメラの ROM ドライバーを使うビルドがリンクできませんでした。`GLB_Set_DBI_CLK()` と MJPEG のクロックゲートが効いていませんでした。起動時のスタックが boot2 のパラメーター領域と重なることがありました。SLT テスターが書き込んだ eFuse の MAC を読み出せませんでした。`ipro6_demo` の UVC サンプルは、IPRO6 の USB パスを使うようにしてビルドできるようになりました。`iperf -a` で接続のない TCP サーバーを停止できるようになり、UDP クライアントは実際に送信したデータグラムにだけ番号を付けるようになりました。
- **Windows**：SDK を Windows でビルドし、ボードと通信できるようになりました。

**アプリケーション**

- 合計 49 個：IPRO7 用 41 個、IPRO6 シリーズ用 8 個。V2.4.0 から `ipro7_154_sniffer`、`ipro6m_evk_imagelink`、`ipro6m_evk_bench` が増えました。
- V2.4.0 からのアップグレード：新しいパッケージを展開し、アプリケーションをビルドし直してください。Wi-Fi ライブラリが変わったため、IPRO6S アプリケーションは必ずビルドし直してください。`sec_ecdsa_get_public_key()`、`sec_ecdh_get_public_key()`、`sec_ecdh_get_encrypt_key()` の出力パラメーター `pRx` / `pRy` は `const` ではなくなりました。

リリース前の検証：パッケージ自身のビルドチェック（すべての FreeRTOS アプリケーション、画像伝送、ベンチキット、`defconfig_ipro6m_evk_lcd` を含む IPRO6 シリーズの defconfig 14 組、Zephyr サンプルマトリクスと `twister --build-only`）はすべて成功しました。パッケージを新たに展開し、各アプリケーションに付属するすべての構成を再ビルドしたところ、48 個のアプリケーションの 84 構成がすべてビルドできました（`ipro_agora_sentino` は AOSL の取得が必要なため対象外）。新しいコードのホスト側テストはすべて成功しました。レッドラインスキャンのエラーは 0 件です。ボードでのテストは開発中に行ったもので、今回のパッケージを使ったものではありません。802.15.4 パケットキャプチャと辞書式ログは IPRO7AI Reef V4 で、セキュリティエンジンの修正は Reef V4 上の `ipro_unit_test`（189 項目、失敗 0 件）で、画像伝送は 2 枚の IPRO6M EVK 間で IPRO NOW を使って、ベンチキットは IPRO6M EVK で確認しました。

## IPRO-SDK-V2.4.0 { #v2-4-0 }

リリース日：2026-11-19 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.4.0)

IPRO7 / IPRO7AI と IPRO6S のリリースです。FreeRTOS 用の OpenThread と IPRO6S の Thread Border Router、IPRO6S の Bluetooth Classic（BR/EDR）を追加し、IPRO6S の Wi-Fi と iperf を修正しました。FreeRTOS アプリケーションは 46 個（IPRO7 用 40 個、IPRO6S 用 6 個）です。書き込みには IntelProCube 0.7.0.1 以降を使ってください。

| ダウンロード | サイズ | SHA-256 |
|---|---|---|
| `IPRO-SDK-V2.4.0.tar.gz` | 177.2 MB | `4a848f60a9c67c3b49658672d27def40d5315cfe9bb646eaa852c360c3ffc982` |

**新機能と変更点**

- **IPRO6S の Thread Border Router**：`apps/networking/thread/ipro6s_thread_border_router` は Thread 1.4 ネットワークを Wi-Fi ネットワークに接続します。IPRO6S が OpenThread ホスト（FTD）を実行し、Spinel UART で外付けの無線コプロセッサー（RCP）を使います。Border Routing（OMR プレフィックスと on-link プレフィックス、ルーター広告）、mDNS / DNS-SD、SRP サーバーと Advertising Proxy、DNS-SD Discovery Proxy、Border Agent、Backbone Router を提供します。Wi-Fi のプロファイルと Thread ネットワークはフラッシュに保存され、再起動後に自動的に復帰します。`defconfig_evk` は IPRO6S EVK 用の構成で、Wi-Fi と Thread はコンソールから設定します。[Thread Border Router](../guides/thread-matter.md#border-router) を参照してください。
- **IPRO7AI Reef EVK V4.0 用の 2 つの Thread アプリケーション**（`defconfig_reef`）：`ipro7_uart_rcp` は Border Router の 802.15.4 無線となる OpenThread RCP（UART1、J_IO の 13 / 15 番ピン）、`ipro_thread_ftd_cli` は OpenThread CLI 付きの Thread ルーター / エンドデバイスです。IPRO6S Border Router の README で、3 枚のボードの配線、書き込み、Wi-Fi、ネットワークへの参加、コンピューターから Border Router 経由で Thread デバイスに届くまでを順に説明しています。
- **FreeRTOS 用の OpenThread をパッケージに同梱**：OpenThread（BSD-3）とその FreeRTOS 移植をソースコードで `components/wireless/thread` に、IPRO7 の 802.15.4 MAC をビルド済みライブラリ（`components/wireless/ieee802154/lib/libieee802154.a`）で同梱しています。
- **IPRO6S の Bluetooth Classic（BR/EDR）**：IPRO6S の Bluetooth コントローラー（LE 5.4 + BR/EDR）をビルド済みライブラリ（`libipro_ble_controller_ipro6s_link<N>_br[_release].a`）で提供します。ホストは IPRO7 と同じ Zephyr 4.4 です。IPRO6S EVK 用のサンプルは 2 つです（`defconfig_evk`）。
    - `apps/bluetooth/classic/ipro6s_bt_spp`：スマートフォンやコンピューター向けの Serial Port Profile エコーサーバー。コンソールの `spp send` で送信します。
    - `apps/bluetooth/classic/ipro6s_bt_a2dp_sink`：Bluetooth スピーカー。A2DP sink で、SBC をデコードして I2S（GPIO0 / 1 / 3）から外付け DAC に出力します。AVRCP の再生 / 一時停止 / 次 / 前と曲名に対応します。

    どちらも Secure Simple Pairing を使い、ボンディング情報をフラッシュに保存します。[BLE 開発](../guides/ble.md#ipro6s-btdm)を参照してください。

**修正**

- **IPRO6S の Wi-Fi**：ステーションが待っていないフレームの確認を受け取ると、アソシエーションが止まることがありました。MAC ヘッダーが送信バッファーの 16 KB 境界をまたぐフレームは正しく送信されていませんでした。リセットの判定が符号付きの差分で時間を数えていたため、リンク切断を誤って報告することがありました。Wi-Fi MAC のアサーションは、停止する前に UART0 にファイル名と行番号を出力するようになりました。
- **IPRO6S の iperf**：中断された TCP セッションが接続を 2 回解放していました。UDP クライアントは送信エラーで止まらなくなり、待ってから再試行し、終了時にその回数を報告します。

**アプリケーション**

- 合計 46 個：IPRO7 用 40 個、IPRO6S 用 6 個。V2.3.1 から `ipro6s_thread_border_router`、`ipro7_uart_rcp`、`ipro_thread_ftd_cli`、`ipro6s_bt_spp`、`ipro6s_bt_a2dp_sink` が増えました。
- `ipro6_fmac` には `defconfig_ipro6_fmac_ap` が含まれなくなりました。パッケージにこの構成用の Wi-Fi ライブラリがないため、V2.2.x から V2.3.1 でもビルドできませんでした。
- V2.3.x からのアップグレード：新しいパッケージを展開し、アプリケーションをビルドし直してください。Wi-Fi ライブラリが変わったため、IPRO6S アプリケーションは必ずビルドし直してください。

リリース前の検証：パッケージ自身のビルドチェック（FreeRTOS アプリケーション 39 個、IPRO6S の defconfig 11 組、Zephyr サンプルマトリクスと `twister --build-only`）はすべて成功しました。パッケージを新たに展開し、各アプリケーションに付属するすべての構成を再ビルドしたところ、45 個のアプリケーションの 70 構成がすべてビルドできました（`ipro_agora_sentino` は AOSL の取得が必要なため対象外）。レッドラインスキャンのエラーは 0 件です。新しい Thread とクラシック Bluetooth のサンプル、および再ビルドした IPRO6S Bluetooth コントローラーのアーカイブは、このリリースではビルドのみで確認しており、ボードではまだ動かしていません。

## IPRO-SDK-V2.3.1 { #v2-3-1 }

リリース日：2026-11-14 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.3.1)

V2.3.0 の修正リリースで、アプリケーションは V2.3.0 と同じ 41 個の FreeRTOS アプリケーションです。ダウンロードファイルは `IPRO-SDK-V2.3.1.tar.gz` で、SHA-256 はリリースページに記載しています。[V2.3.0](#v2-3-0) のその他の内容（既知の問題を含む）は V2.3.1 にも当てはまります。

**新機能と変更点**

- **IPRO6S アプリケーションの OTA**：`apps/platform/ipro6_demo` に構成 `defconfig_ipro6_lpwifi_ota` を追加しました。`defconfig_ipro6_lpwifi` の Wi-Fi ステーションに、OTA コンポーネントとコンソール UART（UART0、GPIO28 / 29）の `ota_uart` コマンドを加えたものです。boot2 と IntelProCube 自身の 2 MB パーティションテーブル（IntelProCube 0.7.0.1 以降：`chips/ipro6/partition/partition_cfg_2M.toml`、FW slot A 1200 KB、slot B 736 KB）で書き込みます。その後のパッケージは FW slot B に書き込まれ、boot2 がインストールします。`tools/create_ota.py` は `--hw-ver IPRO6_M_V1.0` で IPRO6 用のパッケージを作成します。`components/sys/ipro_ota/README.md` に IPRO6 の節があります。IPRO Workbench 0.3.0 はこれらのパッケージを作成して送信できます。

**修正**

- **IPRO6S のタイマー PDS スリープのウェイクアップ要因**：アクセスポイントに接続していない状態のタイマースリープで、ウェイクアップ要因が `0x0 (UNKNOWN)` と報告されていました。現在は `0x1 (RTC)` です（`ipro6_demo` の `lp sleep`、IPRO Workbench の Low Power ページ）。

## IPRO-SDK-V2.3.0 { #v2-3-0 }

リリース日：2026-11-13 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.3.0)

IPRO7 / IPRO7AI と IPRO6S のリリースです。すべての転送方式で共通の OTA コンポーネント、ボード自身の USB から書き込む IPRO7AI Sensor Tag の公開サンプル、IPRO6S のビルド時刻行を追加しました。FreeRTOS アプリケーションは 41 個（IPRO7 用 38 個、IPRO6S 用 3 個）です。[IPRO Workbench 0.2.1](https://github.com/INTELPRO-INC/ipro-workbench/releases/tag/v0.2.1)（[IPRO Workbench](../workbench/index.md) を参照）と IntelProCube 0.7.0.1 以降を組み合わせて使ってください。

| ダウンロード | サイズ | SHA-256 |
|---|---|---|
| `IPRO-SDK-V2.3.0.tar.gz` | 163.4 MB | `0f39c1d2551be0aa748bfee6613ec3c8cb5cfa6b1cea310780f9d58ce216574b` |

**新機能と変更点**

- **OTA コンポーネント** `components/sys/ipro_ota`（`CONFIG_IPRO_OTA`）：すべての転送方式で共通のパッケージ検査です。512 バイトの OTA ヘッダーを読み、ボードが切り替える前にフラッシュに書き込まれたイメージの SHA-256 を確認し、各フラッシュセクターを書き込む直前に消去します。これを使う転送方式は 2 つです。
    - **コンソール UART 経由の OTA**：シェルコマンド `ota_uart <バイト数> [noapply]`（`CONFIG_IPRO_OTA_UART`）。IPRO Workbench 0.2.0 はこれでパッケージをボードに送ります（OTA Package → Send to Board）。
    - **BLE OTA サービス**（UUID 0xFF60、`CONFIG_IPRO_OTA_BLE`）：`ipro_ble_remote` にあったサービスがコンポーネントに移りました。`ipro_ble_remote`（`defconfig_reef`）は SHA-256 が一致しないパッケージを拒否し、スロット全体を先に消去しなくなったため、START から 0.5 秒未満で受信を始めます（従来は約 4 秒）。

    説明は `components/sys/ipro_ota/README.md`、手順は [OTA アップデート](../guides/ota.md)にあります。
- **`ipro7ai_sensor_tag_demo`**：IPRO7AI Sensor Tag ボード用のサンプルです。IMU（ISM330BX：加速度、角速度、温度）、燃料ゲージ（CW2015）、ボタンを読み取り、2 個の LED とブザーを制御します。ボード自身の USB から毎秒 20 行の `名前:値` を出力し、IPRO Workbench 0.2.0 のセンサーダッシュボードがアプリケーションの `dashboard.yaml` に従って表示します。シェルコマンドは `stream`、`rate`、`led`、`beep` です。[サンプル](../examples/index.md)を参照してください。
- **`tools/ipro_dl.py`**：boot2 の USB ダウンローダー経由でボードに書き込みます（Python 標準ライブラリのみ、macOS と Linux）。Sensor Tag のサンプルはこれで書き込みます。IPRO Workbench 0.2.0 も macOS でボード自身の USB ポートに書き込むときに使います（0.2.1 からは Workbench が自分でダウンローダーのプロトコルを扱うため、これを必要としません）。
- **IPRO6S**：起動時に IPRO7 と同様、ビルド日時を含む `Build:` 行を表示するため、IPRO Workbench がボードで動いているファームウェアを判別できます。
- **IPRO6S Wi-Fi**：`wifi_ap_start -b 1 -o 1` で、近隣のネットワークと重なっても 2.4 GHz アクセスポイントが 40 MHz チャネルを保ちます（`-b 1` だけの場合は従来どおり 20 MHz に戻ります）。
- **修正**：DTIM 省電力時に、アクセスポイントのビーコンが近隣のネットワークのためにときどき遅れると、IPRO6S が受信機を開くのが遅すぎてビーコンを受信し損ねていました。受信ウィンドウは定刻のビーコンに合わせたままになりました。
- `ipro6_demo` には、ビルド済みライブラリに対応する構成 `defconfig_ipro6_lpwifi` と `defconfig_ipro6_lp` だけを同梱します。V2.2.x に含まれていた `defconfig_ipro6_lpwifi_ping` は Wi-Fi ライブラリのソースが必要なため、パッケージから外しました。
- パッケージの README：IPRO6S は Wi-Fi と記載しています。

**アプリケーション**

- 合計 41 個：IPRO7 用 38 個、IPRO6S 用 3 個。V2.2.1 から `ipro7ai_sensor_tag_demo` が増えました。
- V2.2.x からのアップグレード：新しいパッケージを展開し、アプリケーションをビルドし直してください。

リリース前にパッケージからビルドして確認した内容：37 個の FreeRTOS アプリケーション（`ipro_agora_sentino` は AOSL を取得したうえで）、同梱の IPRO6S 構成 7 個すべて、`ipro7_evb` と `ipro7ai_evk` の Zephyr サンプルマトリクスと `twister --build-only`。ボード上では、IPRO6S EVK で IPRO Workbench 0.2.0 でビルドした `ipro6_demo`（`defconfig_ipro6_lpwifi`）を IntelProCube 0.7.0.1（`partition_cfg_fw_direct.toml`）で書き込み、`Build:` 行の表示と周囲のアクセスポイントのスキャンを確認しました。IPRO7AI Reef EVK V4.0 では IntelProCube 0.7.0.1 で書き込んだ `ipro7ai_reef_demo` が `reef selftest` に合格しました。IPRO7AI Sensor Tag では `ipro7ai_sensor_tag_demo` をボード自身の USB から書き込み（コンソールからと boot2 のダウンローダーから、`tools/ipro_dl.py` と IPRO Workbench 0.2.0 のそれぞれで）、毎秒 20 行でセンサー値を出力することを確認しました。

### 既知の問題 { #v2-3-0-known-issues }

- [V2.2.0 の既知の問題と注意事項](#v2-2-0-known-issues)は引き続き当てはまります。ただし `ipro6_demo/defconfig_ipro6_lpwifi_ping` はパッケージに含まれなくなりました。`ipro6_fmac/defconfig_ipro6_fmac_ap` には引き続き対応するビルド済みライブラリがありません。
- **ボード自身の USB からの書き込み**：IPRO Workbench 0.2.0 では macOS 版だけが対応しています。IPRO Workbench 0.2.1 以降を使ってください。Windows 11 でもボード自身の USB から書き込めます。[ボード自身の USB から書き込む](../workbench/flash.md#usb-flash)を参照してください。

## IPRO-SDK-V2.2.1 { #v2-2-1 }

リリース日：2026-11-10 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.2.1)

V2.2.0 の修正リリースで、アプリケーションは V2.2.0 と同じ 40 個の FreeRTOS アプリケーションです。ダウンロードファイルは `IPRO-SDK-V2.2.1.tar.gz` で、SHA-256 はリリースページに記載しています。[V2.2.0](#v2-2-0) のその他の内容（既知の問題を含む）は V2.2.1 にも当てはまります。

**修正**

- **IPRO6S の soft-AP**：工場出荷時の MAC アドレスがないチップ（IPRO6S EVK など）では、`wifi_ap_start` がメッセージなしで失敗していました。現在はステーションとアクセスポイントが起動ごとに 1 つのランダムアドレスを共有し、アクセスポイントは最下位ビットだけを反転させます。修正は `ipro6_demo`（`defconfig_ipro6_lpwifi`）と `ipro6_if_wifi`（`defconfig_ipro6_sdio`、`defconfig_ipro6_usb`）のビルド済み `libipro_os_adapter.a` に含まれます。手順は [IPRO6S](../hardware/chips/ipro6s.md#flashing) を参照してください。
- **`ipro_ble_remote` の `make_reef_ota.sh`**：IntelProCube フォルダー内の最新の boot2（0.7.0.1 では v0.6.0）、または `IPRO_BOOT2` で指定したファイルを使います。スクリプトを先に書き換える必要はなくなりました。
- **パッケージの README**：IntelProCube 0.7.0.1 を GitHub から取得する手順（ダウンロードとチェックサム）と、IPRO6S EVK の書き込みコマンド（`--chip-variant IPRO6S`、`partition_cfg_fw_direct.toml`）を記載しました。
- **Zephyr**：`zephyr/subsys/net/ipro_wifi/net_al_zephyr.c` をパッケージ内の lwIP ポートの L2 ソケットインターフェースに合わせました。IPRO6S は引き続き Zephyr では未対応です。

リリース前にパッケージからビルドして確認したもの：IPRO7 の FreeRTOS アプリケーション 36 個、IPRO6S の構成 7 個、Zephyr サンプル。ボード上では、IPRO6S EVK のスキャンと、コンピューターが接続して DHCP アドレスを取得できる soft-AP（macOS と Windows でそれぞれビルド・書き込み）、IPRO7AI Reef EVK の `reef selftest` を確認しました。

### 既知の問題 { #v2-2-1-known-issues }

- **IPRO Workbench 0.1.0 と IPRO6S**：Workbench は IPRO6S のパーティションテーブルを付けずに IPRO6S イメージを書き込むため、ボードが起動しません。IPRO Workbench 0.1.1 以降を使う（[IPRO6S EVK](../workbench/flash.md#ipro6s) を参照）か、[IPRO6S](../hardware/chips/ipro6s.md#flashing) のとおり IntelProCube のコマンドラインで書き込んでください。

## IPRO-SDK-V2.2.0 { #v2-2-0 }

リリース日：2026-11-03 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.2.0)

IPRO7 / IPRO7AI と IPRO6S のデュアルチップリリースで、V2.1.0 を置き換えます。FreeRTOS アプリケーションは 40 個（IPRO7 用 37 個、IPRO6S 用 3 個）です。ダウンロードファイルは `IPRO-SDK-V2.2.0.tar.gz` で、SHA-256 はリリースページに記載しています。

**新機能と変更点**

- **IPRO6S アプリケーションの復活**：`ipro6_demo`（Wi-Fi ステーション / ソフト AP、DTIM 低消費電力）、`ipro6_if_wifi`（SDIO または USB 経由でホストに接続する Wi-Fi ブリッジ）、`ipro6_fmac`（FullMAC ファームウェアとその Flash ローダー）。Wi-Fi MAC、共存、RF のライブラリは同梱の `defconfig_*` ごとにビルド済みで、各設定はその設定用にビルドされたライブラリをリンクします。Reef の FIN Wi-Fi カードのファームウェアは、`ipro6_if_wifi` の `defconfig_ipro6_sdio` です。[IPRO6S](../hardware/chips/ipro6s.md) を参照してください。
- **新しいアプリケーション `ipro_reef_teach`**：IPRO7AI Reef EVK 用の Edge AI ファームウェアで、3 つの Teach ツールを備えています：`image`（USB カメラと分類器）、`voice`（誰が話しているか）、`sensor`（任意のセンサー）。起動時に 1 つのモードが選ばれ、モードごとに独自の USB ID を持ち、IPRO AI Studio から操作します。`tools/teach_web/` を使うとブラウザーで画像 Teach ができます。IPRO AI Studio は [GitHub](https://github.com/INTELPRO-INC/ipro-ai-studio/releases/latest) からダウンロードできます。
- **IPRO Edge AI プラットフォーム V2.0**（`components/ai`）：ランタイム、ツールごとに 1 スロットを持つモデルストア、入力ソース、前処理、アプリケーションフレームワーク。NPU の待機には上限があり、超過するとブロックをリセットしてフェイルクローズの故障状態に入ります。Edge AI ファームウェアは AON ウォッチドッグを有効にします（ダウンロードモードでは無効）。CPU のレイヤーグラフが最後のレイヤーレコードを越えて読み出すことはなくなりました。
- **チップ全体のリセット**：`hal_reboot_full()` は AON ウォッチドッグを通じて、常時オンドメインを含むチップ全体をリセットします。`CONFIG_APP_WATCHDOG` を有効にすると、`platform_init()` は起動の最初からウォッチドッグを有効にします。`ipro_reef_teach` はこれを使ってツールを切り替えます。これにより、カメラを接続した Reef で `image` モードから切り替えた後、次回の起動がリセットするまで停止する問題が修正されました。
- **新しいアプリケーション `ipro7_jpeg_decode`**：ソフトウェア（TJpgDec）で JPEG を RGB565 / RGB888 にデコードします。フォーマットの事前チェックを備え、Huffman テーブルのないカメラの MJPEG フレームにも対応します。IPRO7 の MJPEG ブロックはエンコード専用です。Reef では `defconfig_reef` を使い、コンソールは 921600 baud です。
- **`ipro7ai_reef_demo`**：`mic usb` で Reef を USB マイク（16 kHz、PDM クロックからレート変換）にします。`mic sdrec` は SD カードに WAV ファイルを録音します。
- **`build_freertos.sh`**：`flash` は設定から `--chip-variant` を選択し（Reef と IPRO7AI EVK では `IPRO7AI`）、`-c` または `IPRO_CHIP_VARIANT` で上書きできます。`-P` または `IPRO_FLASH_PT` でパーティションテーブルを渡せます。`flash` が送信する `reboot_dl`、`monitor`、`test` はアプリケーション自身のコンソールボーレートを使います。[ツールのコマンドライン](tools.md#build-cli) を参照してください。
- **BLE コントローラー**：IPRO7 用の 16 個のビルド済みライブラリを本リリースのソースから再ビルドしました。ヘッダーで宣言済みだった `ipro_ble_ctlr_heap_watermarks()` と `ipro_ble_ctlr_link_diag_start()` がリンクできるようになりました。
- **USB デバイス**：RX FIFO のオーバーフローを修正、デイニシャライズ時に切断、CDC-ECM のフレーミングを修正し、USB コンソールが確実に接続されるようになりました。**lwIP**：割り込みからの `sys_mbox_trypost` は FromISR の経路を通ります。Opus は独自の `arch.h` でビルドされます。
- **BSP**：BLE のみのアプリケーション向けに PLL を停止したシステムクロック。`CONFIG_OCRAM_NORET_SCRATCH_ONLY` で RAM の状態を PDS で保持される 64 KB 内に収めます。`hal_lp_enter_fastboot()` は HBN に入ります。PSA アクセラレータードライバーを含むセキュリティエンジン HAL v2。
- サンプルアプリケーションにはネットワークの認証情報が組み込まれていません。

**アプリケーション**

- 合計 40 個：IPRO7 用 37 個、IPRO6S 用 3 個。V2.1.0 と比べて、`ipro_reef_teach`、`ipro7_jpeg_decode`、`ipro6_demo`、`ipro6_if_wifi`、`ipro6_fmac` が新規で、V2.1.0 の話者認識アプリケーションは `ipro_speaker_recog` に名前が変わりました。
- 9 個のアプリケーションに IPRO7AI Reef EVK 用の設定があります。一覧とビルドコマンドは [よくある質問](faq.md#reef-apps) と [IPRO7AI Reef EVK](../hardware/boards/reef-evk.md#examples) にあります。

リリース前にパッケージからビルドして確認したもの：36 個の IPRO7 FreeRTOS アプリケーション（`ipro_agora_sentino` は先に AOSL コアが必要）、IPRO6S の 7 つの設定、`ipro7_evb` と `ipro7ai_evk` 用の Zephyr サンプル。

**含まれないもの**

- IntelProCube 書き込みツール：[GitHub](https://github.com/INTELPRO-INC/ipro-cube/releases) から 0.7.0.1 をダウンロードします。[開発環境の準備](../get-started/environment.md#intelprocube)を参照してください。
- RISC-V ツールチェーン：INTELPRO にお問い合わせください。
- モデル変換ツールを含む IPRO AI Studio：[GitHub](https://github.com/INTELPRO-INC/ipro-ai-studio/releases/latest) からダウンロードしてください。
- IPRO6S 用の BLE コントローラーライブラリと、IPRO6S 用の BLE / BR/EDR アプリケーション。IPRO6S アプリケーションは Wi-Fi のみです。
- Matter。FreeRTOS アプリケーションの Thread（Thread は Zephyr で利用可能）。
- オンターゲットデバッグ（OpenOCD / GDB）の設定、クラッシュダンプ用ホストツール、ボードテストスクリプト、`menuconfig`。
- Zephyr：Reef のボード定義はありません。IPRO6S には対応していません。低消費電力モードはなく、ディスプレイ、カメラ、オーディオコーデック、USB、SD ホスト、イーサネット、NPU のドライバーもありません。
- `ipro_agora_sentino` に必要な AOSL コアと Sentino デバイストリプル：AOSL はアプリケーションの README の説明に従って GitHub から入手します。

### 既知の問題と注意事項 { #v2-2-0-known-issues }

- **Reef ボードヘッダーのコメント**：`bsp/board/ipro7/ipro7ai_reef_board_config.h` のコメントは、以前の（V3.0）キャリアボードの拡張ヘッダーとジャンパーについて記述しています。ピン定義は V4.0 と一致しています。V4.0 のヘッダー、スイッチ、ジャンパーについては、このサイトの [IPRO7AI Reef EVK](../hardware/boards/reef-evk.md) が正となります。
- **ビルド済みライブラリセットがない IPRO6S の設定が 2 つあります**：`ipro6_demo/defconfig_ipro6_lpwifi_ping` と `ipro6_fmac/defconfig_ipro6_fmac_ap` はパッケージに含まれていますが、`CONFIG_WIRELESS_LIB_VARIANT` を設定しておらず、リリース時に確認した設定にも含まれていません。[IPRO6S](../hardware/chips/ipro6s.md) のページに記載した設定を使ってください。
- **`ipro_le_audio_headset`**：アプリケーションの README では、オーディオのレンダリングは現在無効、メディアストリーミングは未検証とされています。オーディオ出力を前提にする前に、README のステータスの節を読んでください。
- **`ipro_throughput_test` のドキュメント**：README と `OPERATION_MANUAL.md` には、本リリースに含まれないデモアプリケーション、Android アプリ、コントローラーのビルドオプション（`CONFIG_BTBLECONTROLLER_LIB` や `link8` など）が記載されています。ビルドと書き込みは README の Build / Flash の節と [BLE スループットテスト](../tutorials/ble-throughput.md) に従ってください。
- **クラッシュ後の待機**：`ipro7ai_reef_demo` と `ipro_reef_teach` は `CONFIG_EXCEPTION_DUMP=y` を設定しているため、クラッシュ後、同梱されていないホストツールを待って `==DUMP_READY:2000000==` を表示し続けます。診断情報を保存して SW2 を押すか、この設定を `n` にしてください。[クラッシュの解析](debugging.md#crash-analysis) を参照してください。
- **`build_freertos.sh` は IPRO7 のみ書き込めます**：常に `--chipname ipro7` を渡し、`--boot2` や `--mfg` は渡せません。IPRO6S のイメージ、`ipro_ble_remote` の OTA ビルド、`ipro_reef_teach` は IntelProCube で直接書き込んでください。
- **README に記載されているが同梱されていないもの**：一部のコンポーネントやアプリケーションの README は、本リリースに含まれないアプリケーション、ツール、ドキュメント（ボードのユーザーガイドや Edge AI プログラミングガイドなど）に言及しています。ドキュメントは INTELPRO から入手できます。[ドキュメント](../documents/index.md) を参照してください。

## Online Setup 3.6.0 { #tools-3-6-0 }

リリース日：2026-11-04 · [インストーラーのダウンロード](https://github.com/INTELPRO-INC/ipro-sdk-releases/releases/tag/v3.6.0)

Windows 用オンラインインストーラーです。SDK V2.2.0 をインストールする際、SDK の Windows でのビルドの問題を修正します：IPRO ツールチェーンの認識（判定時に `/dev/null` をコンパイルしていたため、Windows のビルドはすべて標準 GCC のフラグと DSP 非対応のビルド済みライブラリにフォールバックしていました）、CMake 4 で Ninja によるビルドを失敗させるビルドメッセージ、シリアルコンソール。また、PowerShell 用の `build_freertos.ps1` を追加します。SDK only と Full は同じ SDK をインストールするようになり、その SDK は組み合わせるツールチェーンに合わせて準備されます。既存の環境に、何も上書きせずに SDK やツールチェーンを追加できます。ツールチェーンは引き続き GCC 13.1.1、Extension は 3.3.0 のままです。[Windows のセットアップと VS Code](../get-started/windows.md) を参照してください。

## IPRO-SDK-V2.1.0 { #v2-1-0 }

リリース日：2026-10-16 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.1.0)

Zephyr RTOS への対応を追加しました。FreeRTOS アプリケーションは IPRO7 を対象とし、合計 35 個です。

**新機能と変更点**

- **Zephyr RTOS**：SDK は `ipro7_evb` と `ipro7ai_evk` 用の Zephyr v4.4.0 モジュール（`zephyr/module.yml`、`west.yml`）でもあります。GPIO、UART、SPI、I2C、PWM、ADC、DAC、カウンターと RTC、ウォッチドッグ、Flash、DMA、エントロピー、I2S / PDM などのドライバー、Bluetooth LE（IPRO BLE コントローラーのビルド済みライブラリ上の Zephyr ホスト）、IEEE 802.15.4 と OpenThread、sysbuild による MCUboot、BLE 経由のイメージアップロード（MCUmgr SMP）を備えています。`tools/zephyr/bootstrap.sh` から始めてください。[Zephyr RTOS](../guides/zephyr.md) を参照してください。
- RF ドライバーと IEEE 802.15.4 MAC は Zephyr 用のビルド済みライブラリとして提供されます（`components/wireless/rf/ipro7_rf/lib/zephyr/`、`components/wireless/ieee802154/lib/zephyr/`）。
- **新しいアプリケーション `ipro_agora_sentino`**：IPRO7AI Reef EVK 上の Sentino クラウド AI 音声。BLE によるプロビジョニング、IPRO6S FIN カード経由の Wi-Fi、MQTT、Agora RTC を備えています。ビルド済みの Agora RTC SDK と AOSL の IPRO7 移植版を同梱しています。AOSL コア、Sentino プラットフォームが発行するデバイストリプル、FIN カードのファームウェアは、アプリケーションの README の説明に従って別途入手します。
- **IPRO7AI Reef EVK の水晶発振子調整**：Reef ビルドでは RF 水晶発振子の capcode をデフォルトで 95 に設定し、起動時と RF の初期化のたびに適用します（`CONFIG_IPRO7_XTAL_CAPCODE`。アプリケーションの設定で明示した値が優先されます）。ビルド済みの RF ライブラリと IEEE 802.15.4 ライブラリは、この値をアプリケーションから受け取ります。Zephyr では、Reef で `CONFIG_SOC_IPRO7_XTAL_CAPCODE=95` を設定してください。
- **ツール**：`tools/serial_monitor.py`（`--timeout 0` で Ctrl-C まで実行。Linux でも高速ボーレートが使用可能）と `tools/zephyr/` を追加しました。`build_freertos.sh` と Zephyr スクリプトは、シリアルポートを `-p` / `IPRO_SERIAL_PORT` から取得するか、接続されている唯一の USB シリアルポートを使います。書き込みツールは `IPRO_FLASH_TOOL` または `PATH` から取得します。
- IPRO BLE コントローラーの IPRO7 用ビルド済みライブラリ 16 個を更新しました。

**アプリケーション**

- FreeRTOS アプリケーション 35 個。V2.0.9 と比べて `ipro_agora_sentino` が新規です。
- V2.0.1 と比べて 7 個が新規です：`ipro7ai_reef_demo`、`ipro7ai_evk_launcher`、`ipro7ai_evk_person_detect`、`ipro7ai_evk_rps`、`ipro7_uvc_cam`、`ipro_ai_link`、`ipro_agora_sentino`。IPRO6S の 3 つのアプリケーション（`ipro6_btdm_phyrf`、`ipro6_demo`、`ipro6_if_wifi`）は提供されなくなりました。

**含まれないもの**

- IPRO6S アプリケーション、BLE コントローラーライブラリ、`ipro6_rf`：パッケージの README にはまだ IPRO6S の記載がありますが、本リリースにはいずれも含まれていません。当時、IPRO6S の開発には V2.0.1 を使うことになっていました。V2.2.0 から IPRO6S アプリケーションが復活しています。[IPRO6S](../hardware/chips/ipro6s.md) を参照してください。
- IPRO6S 側の Wi-Fi ファームウェア（Reef の FIN カードを含む）：INTELPRO にお問い合わせください。
- Matter。FreeRTOS アプリケーションの Thread（Thread は Zephyr で利用可能）。モデル変換ツール。
- 別途入手する IntelProCube 書き込みツールと RISC-V ツールチェーン。

**既知の制限事項**

- `ipro_ble_remote/defconfig_lowpower` は BLE コントローラーをソースビルドに切り替えるため、このパッケージからはビルドできません。
- `build_freertos.sh flash` は `--chip-variant` も `--pt` も渡さず、`monitor` は常に 115200 baud を使います。IPRO7AI ボードや 921600 baud のアプリケーションでは、ツールを直接使ってください。V2.2.0 で改善されています。[IPRO-SDK-V2.2.0](#v2-2-0) を参照してください。
- Zephyr にはまだ低消費電力モードがなく、ディスプレイ、カメラ、オーディオコーデック、USB、SD ホスト、イーサネット、NPU のドライバーも、IPRO7AI Reef EVK のボード定義もありません。

リリース時に実施したビルドとボード上での確認は、GitHub のリリースページに記載しています。

## IPRO-SDK-V2.0.9 { #v2-0-9 }

リリース日：2026-10-15 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.0.9)

V2.1.0 の前の IPRO7 リリースです。アプリケーションは 34 個、Zephyr はありません。

- IPRO7AI Reef EVK の新しい出荷時ファームウェア `ipro7ai_reef_demo`：LED、ボタン、スピーカーとヘッドホン、マイク、SD カード、OV5640 / OV2640 カメラ。`defconfig_wifi_ipro6s` で IPRO6S FIN カード経由の Wi-Fi と RTSP カメラストリームを追加します。
- 新しい EVK ボードライブラリ `components/board/ipro7ai_evk` を使った、IPRO7AI EVK 用の新しいアプリケーション `ipro7ai_evk_launcher`、`ipro7ai_evk_rps`、`ipro7ai_evk_person_detect`。
- 新しい `ipro7_uvc_cam`（USB UVC カメラ）と `ipro_ai_link`（IPRO AI Studio の Run on board 用）。
- AI ライブラリ `libai.a` は SD カードからモデルを読み込めます。ビルド済みライブラリにビルドマシンのパスは含まれていません。
- IPRO7 アプリケーションのみです。IPRO6S の開発には V2.0.1 を使ってください。

## Online Setup 3.5.0 { #tools-3-5-0 }

リリース日：2026-09-10 · [インストーラーのダウンロード](https://github.com/INTELPRO-INC/ipro-sdk-releases/releases/tag/v3.5.0)

実行のたびに公式の IPRO-SDK リリースを検出し、`.tar.gz` 形式の SDK アーカイブを受け付け、フルインストールでは古い Windows リンカー向けにビルド済みライブラリを準備します。

## IPRO-SDK-V2.0.1 { #v2-0-1 }

リリース日：2026-09-09 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/IPRO-SDK-V2.0.1)

IPRO6S への対応拡大と 31 のアプリケーションプロジェクトを含む V2.0 に続く、BLE オーディオの連続転送のためのメンテナンスリリースです。

- 継続的な転送中の Bluetooth ホストのキュー公開のアトミック性を修正しました。
- PDM 録音は、240 秒の PSRAM リングバッファーと 30 秒ごとの自動チャンク分割により、論理時間で最大 4 時間に対応します。Android はチャンク間も高い接続優先度を維持します。
- PDM は `link2` コントローラー、1 接続のホスト、2M PHY を使います。EVB / EVK 用の設定と Android コンパニオンアプリのソースを同梱しています。
- IPRO6S の Wi-Fi / BR/EDR リファレンス、SDIO リンクの両端、NPU / TFLM のサンプル、同梱の `.inm` / `.tflite` モデルを追加しました。
- `ipro_unit_test` と Linux x86-64 用 CMake を同梱しています。1.2.1 にあった `serial_monitor.py` と `PREBUILT-ARCHIVES-STRIPPED.txt` は含まれていません。

公開されたリリースでは、31/31 のアプリケーションのビルドと、Pixel 7a と IPRO7AI ボードによる 5 分間の録音テストの結果が報告されています：960,000 バイトのチャンク 10 個、パケットの欠落やシーケンスの欠番なし、リングの折り返し成功、84.2–91.2 KB/s の安定した転送。これらの結果はそのテスト環境でのものであり、すべてのボードやスマートフォンで保証されるものではありません。

## Online Installer 3.4.0 { #tools-3-4-0 }

[インストーラーのダウンロード](https://github.com/INTELPRO-INC/ipro-sdk-releases/releases/tag/v3.4.0)

動的な公開カタログ、パッケージごとに独立したバージョン、フルインストール時の互換性の選択、キャッシュによるオフラインインストールを追加しました。Extension は 3.3.0 のままです。このバージョンはカタログに登録された SDK（安定版は 1.2.1）のみをインストールします。SDK V2.2.0 をインストールするには 3.6.0 を使ってください。[Windows のセットアップと VS Code](../get-started/windows.md) を参照してください。

## 開発ツール：Windows インストーラー / Extension 3.3.0 { #tools-3-3-0 }

インストーラーと Extension はそれぞれ独立してバージョン管理されています。このリリースは SDK V1.2.1 に対応します。Windows のウィザードには Full、Extension only、SDK only のモードがあります。Extension には、Control Center と内蔵の Windows シリアルモニターに加えて、VSIX、SDK の ZIP / フォルダー、Git スナップショットからのコンポーネント更新が追加されました。[Windows のセットアップと VS Code](../get-started/windows.md) と [VS Code Extension](../guides/vscode.md) を参照してください。

## IPRO-IPRO7-SDK-V1.2.1 { #v1-2-1 }

リリース日：2026-09-08 · [GitHub リリース](https://github.com/INTELPRO-INC/IPRO-SDK/releases/tag/v1.2.1)

- `ipro_bt_host` に Zephyr 4.4 ホスト、`ipro_ble_controller` に IPRO BLE コントローラー（ビルド済みライブラリ）。
- 16 個のコントローラーアーカイブ：4 つの ACL バリアント × 2 つの機能プロファイル × debug / release。コントローラーのソースは含まれていません。
- IPRO7 側の `ipronet_host` と `sdiowifi` コンポーネント、および `ipro7_sdio_wifi`。対応する IPRO6S ファームウェアは別途入手します。
- AI 推論は `components/ai/lib/libai.a` とヘッダーで提供されます。`.blai` モデルファイルは含まれていません。
- `tools/serial_monitor.py` を同梱しています。書き込みツール、ボードテストスクリプト、クラッシュパーサー、OpenOCD 設定は別途提供です。
- `PREBUILT-ARCHIVES-STRIPPED.txt` のとおり、2.41 より古い binutils との互換性のため、AI、ISP、RF、LC3、低消費電力フレームワークのアーカイブからデバッグ情報を削除しています。これらのライブラリ内でソースレベルのステップ実行はできません。

| アプリケーション | パス | 説明 |
|---|---|---|
| `ipro_ble_remote` | `apps/bluetooth/ble/ipro_ble_remote/` | GATT サービス、画像転送、OTA |
| `ipro_ble_transparent` | `apps/bluetooth/ble/ipro_ble_transparent/` | UART / BLE 透過転送 |
| `ipro_throughput_test` | `apps/bluetooth/ble/ipro_throughput_test/` | 双方向の BLE スループットテスト |
| `ipro_ble_hid_keyboard` | `apps/bluetooth/ble/ipro_ble_hid_keyboard/` | HID over GATT キーボード |
| `ipro_le_audio_headset` | `apps/bluetooth/le_audio/ipro_le_audio_headset/` | DAC / USB オーディオ出力の設定を持つ LE Audio ヘッドセット |
| `ipro_pdm_mic_demo` | `apps/multimedia/ipro_pdm_mic_demo/` | PDM マイクの録音、BLE 転送、LC3 圧縮 |
| `ipro7_demo` | `apps/platform/ipro7_demo/` | 周辺機能、画像処理、オーディオ、イーサネットのデモ |
| `ipro7_sdio_wifi` | `apps/platform/ipro7_sdio_wifi/` | IPRO6S を Wi-Fi 無線として使う IPRO7 SDIO ホスト |
| `ipro7ai_evk_demo` | `apps/platform/ipro7ai_evk_demo/` | IPRO7AI EVK のディスプレイ、カメラ、オーディオ、AI / BLE の設定 |

V1.0.1 の画像キャプチャー、単体の BIS ソース / シンク、クラウドオーディオゲートウェイ、音声アシスタントのアプリケーションは、このリリースには含まれていません。

## IPROREL-IPRO7-V1.0.1 { #v1-0-1 }

リリース日：2026-03-13 · プラットフォーム：IPRO7（RISC-V RV32IMAFC）

プラットフォーム、BLE、ISP、LE Audio を統合した IPRO7 SDK のフル提供パッケージです。9 個のリファレンスアプリケーション、Zephyr ベースの BLE ホスト、ビルド済みの linkN コントローラーライブラリ、統一されたビルドシステムを含みます。

| カテゴリー | アプリケーション | 説明 |
|---|---|---|
| bluetooth/ble | `ipro_ble_remote` | GATT サービスのデモ（LED、Button、UART、OTA、画像転送） |
| bluetooth/ble | `ipro_ble_transparent` | AT コマンドインターフェースを備えた BLE 透過データ転送 |
| bluetooth/ble | `ipro_ble_img_capture` | BLE 画像アップロードサービス付きの画像キャプチャー（OTA を含む） |
| bluetooth/ble | `ipro_throughput_test` | 双方向の BLE スループットテスト（2M PHY + DLE） |
| bluetooth/le_audio | `ipro_le_audio_headset` | GAF / BAP のユニキャストとブロードキャストのヘッドセット（LC3） |
| bluetooth/le_audio | `ipro_le_audio_bis_source` | Auracast 互換の BIS ブロードキャストソース |
| bluetooth/le_audio | `ipro_le_audio_bis_sink` | BIS ブロードキャストシンク（BASE の解析とオーディオのリサンプリング） |
| multimedia | `ipro_agora_sentino` | Agora RTC クラウドオーディオストリーミングゲートウェイ（イーサネット / USB NCM 経由のネットワーク） |
| platform | `ipro7_demo` | IPRO7 プラットフォームの周辺機能デモ |

- BLE スタック：Zephyr ベースのホスト（GAP、GATT、L2CAP、SMP、ISO、LE Audio）。IPRO BLE コントローラーのビルド済みライブラリは、標準 BLE（`link1_periph`、`link1`–`link8`）、LE Audio（`link1_leaudio`、`link2_leaudio`）、BLE 5.4 + LE Audio（`link1_leaudio_53_54`、`link2_leaudio_53_54`、`link4_leaudio_53_54`）、BLE 5.3 / 5.4（`link1_53`、`link1_54`、`link2_54`）の各バリアント。
- ビルド済みライブラリ：`isp_algorithm`（ISP 画像処理）、`ipro7_rf`（RF ドライバー）、`liblc3`（LC3 コーデック）、`lp_framework`（低消費電力フレームワーク）。
- 既知の制限事項：BLE コントローラーのソースは含まれず、ビルド済みの linkN バリアントのみです。`CONFIG_BLE_FORCE_SOURCE_BUILD` には対応していません。

## IPRO-BLE-SDK-V0.0.1 { #v0-0-1 }

リリース日：2026-02-12 · プラットフォーム：IPRO7（RISC-V RV32IMAFC）

IPRO BLE SDK の最初の正式リリースです。10 個のアプリケーション、Zephyr ベースの BLE ホスト、ビルド済みのコントローラーライブラリ、統一されたビルドシステムを備えた BLE 5.4 と LE Audio の開発環境です。

- BLE アプリケーション：BLE Remote（GATT サービスのデモ）、Throughput Test（双方向スループット）、HID Keyboard（HOGP）、Transparent Data（AT コマンドによる透過転送）。
- LE Audio アプリケーション：LE Audio Headset（GAF / BAP のユニキャストとブロードキャスト）、BIS Broadcast Source（Auracast 互換）、BIS Broadcast Sink（BASE の解析とリサンプリング）、Walkie-Talkie（BIS ベースのプッシュトゥトーク）。
- ESL アプリケーション：ESL Tag（Bluetooth ESL Profile タグ）、ESL Gateway（ESL タグ用のアクセスポイント）。
- BLE スタック：IPRO BLE コントローラーのビルド済みライブラリ（linkN バリアント。このリリースで `link2_54` を追加）、ビルド済みの RF ドライバー（`ipro7_rf`）と LC3 コーデック（`liblc3`）。従来の btprofile コンポーネントは削除され、アプリケーションは全面的に Zephyr の `bt_*` API を使います。
- ビルドシステム：統一 CLI `./build_freertos.sh <app> build flash monitor`、ベンダー製と標準の GCC ツールチェーンの自動検出、Kconfig ベースの設定。
- 要件：`/opt/toolchain/riscv_ipro7/` の RISC-V ツールチェーン、CMake 3.19 以降、Ninja、Python 3.8 以降。
- 既知の制限事項：コントローラーのソースは含まれていません。`ipro_blecontroller_test`（UART HCI モード）はコントローラーのソースが必要なため含まれていません。`CONFIG_BLE_FORCE_SOURCE_BUILD` には対応していません。
