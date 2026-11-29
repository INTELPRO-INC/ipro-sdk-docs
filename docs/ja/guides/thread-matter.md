---
title: "Thread と Matter"
description: 本リリースでの Thread と Matter — IPRO6S の Thread Border Router と Reef V4 の Thread アプリケーション（FreeRTOS）、IPRO7 EVB 上の Zephyr RTOS で動く OpenThread、統合前の確認事項、Matter の見通し
migrate_from:
  - "matter-thread.html"
not_migrated:
  - "matter-thread.html#npu-embedding-stream"
---

# Thread と Matter

Thread は FreeRTOS と Zephyr RTOS の両方で使えます。FreeRTOS では、SDK が OpenThread をソースコードで、IPRO7 の IEEE 802.15.4 MAC をビルド済みライブラリで提供します。IPRO6S が Thread ネットワークを Wi-Fi ネットワークに接続する Thread Border Router を実行し、IPRO7AI Reef EVK V4.0 がその無線コプロセッサー（RCP）と Thread デバイスを実行します。Zephyr RTOS では、Zephyr の OpenThread が SDK の 802.15.4 ドライバーの上で動作します。本リリースには Matter スタックがありません。

!!! abstract "要点"
    - **Thread（FreeRTOS）**：OpenThread（Thread 1.4）のソースコードは `components/wireless/thread` にあります。`ipro6s_thread_border_router`（IPRO6S EVK、`defconfig_evk`）、`ipro7_uart_rcp` と `ipro_thread_ftd_cli`（Reef V4、`defconfig_reef`）で Border Router の環境一式になります。
    - **Thread Border Router**：IPRO6S が OpenThread ホストを実行し、UART（Spinel）で Reef V4 上の RCP を使い、Wi-Fi で IP ネットワークに接続します。Wi-Fi と Thread はコンソールから設定します。リファレンスデザインであり、Thread 認証を取得した製品ではありません。
    - **Thread（Zephyr RTOS）**：サンプルのボードは `ipro7_evb`。Zephyr の OpenThread シェルサンプル用の設定フラグメントを `zephyr/samples/ieee802154_shell/` に同梱しています。
    - **Matter**：V2.4.1 には含まれていません。Matter スタック、アプリケーション、ビルドコマンドはありません。INTELPRO にお問い合わせください。
    - このページのいかなる記述も、本リリースが Thread または Matter の認証を取得していることを意味するものではありません。

## 提供状況 { #overview }

| 項目 | 本リリースでの状況 |
|---|---|
| Matter スタックとアプリケーション | 含まれていません |
| Thread（OpenThread） | FreeRTOS：IPRO6S（Border Router のホスト）と IPRO7（Reef V4 上の RCP と Thread デバイス）。Zephyr RTOS：サンプルのボードは `ipro7_evb` |
| Thread Border Router | `ipro6s_thread_border_router`：IPRO6S EVK と RCP の Reef V4、Wi-Fi をバックボーンに使用。リファレンスデザインで、Thread 認証は取得していません |
| IEEE 802.15.4 無線 | IPRO7：FreeRTOS 用のビルド済み MAC ライブラリ（`components/wireless/ieee802154/lib/libieee802154.a`）。ビルド済みの MAC と RF のライブラリを使う Zephyr ドライバー |
| BLE（コミッショニングに使用可能） | FreeRTOS と Zephyr で利用可能。Matter とは統合されていません |

## Thread Border Router（IPRO6S、FreeRTOS） { #border-router }

IPRO6S が OpenThread ホスト（Thread 1.4、FTD）と Wi-Fi ステーションを実行します。1 枚目の Reef V4 は OpenThread RCP を実行して Border Router の 802.15.4 無線となり、UART で Spinel プロトコルにより接続します。2 枚目の Reef V4 は Thread デバイスを実行するので、各ステップを机上で確認できます。

```mermaid
flowchart LR
  PC["コンピューター"] --- AP["Wi-Fi アクセスポイント"]
  AP -- "Wi-Fi" --- BR["IPRO6S EVK<br/>ipro6s_thread_border_router"]
  BR -- "UART（Spinel）" --- RCP["Reef V4 #1<br/>ipro7_uart_rcp"]
  RCP -. "Thread" .- DEV["Reef V4 #2<br/>ipro_thread_ftd_cli"]
```

| ボード | アプリケーション | 構成 | 役割 |
|---|---|---|---|
| IPRO6S EVK（V1.0 ボードまたは V2 ボード） | [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md) | `defconfig_evk` | Border Router：OpenThread ホスト、Wi-Fi ステーション、Border Routing、mDNS / SRP、Border Agent |
| Reef V4 #1 | [`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md) | `defconfig_reef` | RCP：Border Router の 802.15.4 無線 |
| Reef V4 #2 | [`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md) | `defconfig_reef` | Thread デバイス：OpenThread CLI 付きのルーター / エンドデバイス |

ほかに、各ボードのコンソールケーブル（IPRO Debug Probe または 3.3 V の USB シリアル変換アダプター）、メス-メスのジャンパーワイヤー 3 本、コンピューターも接続する 2.4 GHz の WPA2-Personal アクセスポイント、IntelProCube 0.7.0.1 以降（以下 `<ICUBE>`）が必要です。Reef V4 #1 の microSD スロットは空のままにしてください。RCP の UART ピンはスロットの電源スイッチとカード検出のピンを兼ねています。

### 配線 { #br-wiring }

IPRO6S の UART1 を使います。1,000,000 baud、8N1、フロー制御なしで、TX を RX に接続します。

| 信号 | IPRO6S EVK V1.0 ボード（H1） | IPRO6S EVK V2 ボード（J_GPIO） | Reef V4 #1（J_IO） |
|---|---|---|---|
| BR TX → RCP RX | 3 番ピン（GPIO1） | 11 番ピン（GPIO1） | 15 番ピン（GPIO15） |
| BR RX ← RCP TX | 1 番ピン（GPIO0） | 10 番ピン（GPIO0） | 13 番ピン（GPIO14） |
| GND | 2 番ピン | 2 番ピン | 14 番ピン |

各ボードのコンソールは、それぞれのユーザーガイドのとおりに接続します（EVK は J_UART、各 Reef は U6）。

### ビルド、書き込み、接続 { #br-setup }

<div class="ipro-steps" markdown>

1. **3 つのアプリケーションをビルド**：SDK のルートで次を実行します。

    ```bash
    make -C apps/networking/thread/ipro6s_thread_border_router DEFCONFIG=defconfig_evk
    make -C apps/networking/thread/ipro7_uart_rcp DEFCONFIG=defconfig_reef
    make -C apps/networking/thread/ipro_thread_ftd_cli DEFCONFIG=defconfig_reef
    ```

    各ビルドの最後にリンカーのメモリー使用量の表が表示され、続いて `Built target` が表示されます。イメージは `apps/networking/thread/` の下の `ipro6s_thread_border_router/build_evk/build_out/ipro6s_thread_border_router_IPRO6.bin`（約 1.5 MB）、`ipro7_uart_rcp/build_reef/build_out/ipro7_uart_rcp_IPRO7.bin`、`ipro_thread_ftd_cli/build_reef/build_out/ipro_thread_ftd_cli_IPRO7.bin` です。

2. **2 枚の Reef に書き込み**：Reef をダウンロードモードにし（SW1 BOOT を押したまま SW2 RESET を押して離し、SW1 を離す）、`<ICUBE>` で次を実行します（Linux では `./ipro_iot_tool_linux`）。

    ```bash
    ./ipro_iot_tool_macos --chipname ipro7 --chip-variant IPRO7AI \
        --port /dev/cu.usbserial-XXXX --baudrate 921600 \
        --pt chips/ipro7/partition/partition_cfg_2M.toml \
        --firmware <SDK>/apps/networking/thread/ipro7_uart_rcp/build_reef/build_out/ipro7_uart_rcp_IPRO7.bin
    ```

    Reef V4 #2 には `ipro_thread_ftd_cli` のイメージを使います。ツールは書き込みに失敗しても 0 で終了します。最後に `[All Success]` が表示された場合だけが成功です。

3. **IPRO6S EVK に書き込み**：IPRO Debug Probe の、名前が `02` で終わる UART ポートを使います。ツールがプローブ経由でチップをダウンロードモードにします。

    ```bash
    ./ipro_iot_tool_macos --chipname ipro6 --chip-variant IPRO6S \
        --port /dev/cu.usbmodemXXXX02 --baudrate 2000000 \
        --pt chips/ipro6/partition/partition_cfg_fw_direct.toml \
        --firmware <SDK>/apps/networking/thread/ipro6s_thread_border_router/build_evk/build_out/ipro6s_thread_border_router_IPRO6.bin
    ```

    最後に `[All Success]` が表示されます。Wi-Fi のプロファイルと Thread ネットワークはファームウェアのパーティションの外、フラッシュアドレス 0x1F8000 に保存されるため、Border Router のイメージを書き直しても消えません。

4. **3 枚のボードを起動**：115200 baud でコンソールを 3 つ開きます。Reef V4 #1 の SW2 を押すと次が表示されます。

    ```text
    IPRO7 OpenThread UART RCP: UART1 TX=GPIO14 RX=GPIO15 @ 1000000
    ```

    RCP はそれ以降何も表示しません。Reef V4 #2 の SW2 を押すと `IPRO Thread FTD CLI Application` と `THREAD_DSET: applying compiled-in defaults (first boot)` が表示され、チャネル 15 でネットワーク `IPRO-Thread` を開始します。数秒後、`ot state` は `leader` を返します。EVK は書き込み後にツールがリセット済みです（あとで再起動するときは RESET を押します）。数秒以内に Border Router が RCP を見つけます。

    ```text
    IPRO6S RCP host ready, Thread version 5
    ```

    バージョン 5 は Thread 1.4 です。

5. **Wi-Fi に接続して保存**：Border Router のコンソールで次を入力します。

    ```text
    ipro /> wifi_sta_connect <SSID> <パスワード>
    ipro /> br_wifi_save
    ```

    1 行目の数秒後に `Backhaul: Wi-Fi address acquired` が表示されます。`br_wifi_save` は `Save result=0 (0=stored)` を表示し、再起動後は自動的に再接続します。プロファイルは暗号化せずに保存されます。`br_wifi_clear` で削除できます。

6. **Thread ネットワークに参加**：Thread デバイスと同じネットワークパラメーターを入力します。次は `ipro_thread_ftd_cli` に組み込まれたデモ用の値で、机上のテスト専用です。`<extended PAN ID>` は `dead00beef00cafe`、`<network key>` は `00112233445566778899aabbccddeeff` に置き換えます。 <!-- redline-ignore: commit-hash -->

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

    各コマンドは `Done` を返します。Border Router はまず `child` として参加し、2 分ほどで `ot state` が `router`（または `leader`）になります。

7. **Border Routing を確認**：

    ```text
    ipro /> ot br state
    running
    Done
    ipro /> ot br omrprefix
    Local: fd5a:3d1b:9e2c:1::/64
    ```

    プレフィックスは Border Router が生成するため、表示は異なります。Wi-Fi ネットワークからは、この OMR プレフィックスのアドレスで Thread デバイスに届きます。

8. **コンピューターから Thread デバイスに ping**：Reef V4 #2 で `ot ipaddr` を入力し、OMR プレフィックスで始まるアドレスを確認します。同じ Wi-Fi ネットワークに接続したコンピューターで次を実行します。

    ```bash
    ping6 -c 5 <OMR アドレス>      # macOS
    ping -6 -c 5 <OMR アドレス>    # Linux
    ```

    5 回の応答が返ります。macOS はルートを自動で追加します。Linux では先に `sudo sysctl -w net.ipv6.conf.wlan0.accept_ra_rt_info_max_plen=64` を実行し（`wlan0` は使用する Wi-Fi インターフェースに置き換えます）、次のルーター広告まで最大 1 分待ちます。Border Router で `reboot` を入力すると、保存したプロファイルで Wi-Fi に再接続し、Thread ネットワークを再開します（`Backhaul: Thread resume result=0`）。

</div>

| 症状 | 原因 | 対処 |
|---|---|---|
| `IPRO6S BR up without Thread: RCP failure (rcp_status)` | Border Router が Spinel の応答を受け取っていない | TX→RX の交差接続と GND を確認します。Reef V4 #1 が `defconfig_reef` でビルドした `ipro7_uart_rcp` を実行し、起動メッセージを表示し、microSD カードが挿さっていないことを確認します。Reef V4 #1 をリセットしてから Border Router をリセットします |
| `ot state` が `detached` のまま | ネットワークパラメーターが異なる、または Thread デバイスが動いていない | 両方のボードで `ot dataset active` を比較します。チャネル、PAN ID、拡張 PAN ID、ネットワークキーが一致している必要があります |
| Border Router からは応答があるが、コンピューターからはない | コンピューターに OMR プレフィックスへのルートがない | macOS：次のルーター広告を待つか、Wi-Fi をオフにしてからオンにします。Linux：上記の `accept_ra_rt_info_max_plen` の設定。アクセスポイントが Wi-Fi クライアント間の IPv6 マルチキャストを遮断していないか確認します |

詳しい手順、コンソールコマンド、構成キーは [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md)、[`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md)、[`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md) を参照してください。

## 802.15.4 パケットキャプチャ { #sniffer }

V2.4.1 から、`apps/networking/thread/ipro7_154_sniffer` を使うと、1 枚の IPRO7 ボードを 802.15.4 のパケットキャプチャ装置にできます。受信のみを行い送信はしない（自動 ACK を無効にしたプロミスキャスモード）ため、聞いているネットワークに影響を与えません。受信した各フレームは、チャネル、RSSI、LQI、タイムスタンプとともに、コンソール UART 経由でバイナリレコードとしてコンピューターに送られます。FCS エラーのフレームもデフォルトで保持され、Wireshark が印を付けて表示します。

<div class="ipro-steps" markdown>

1. **ビルドします。** `make -C apps/networking/thread/ipro7_154_sniffer` を実行します。イメージは `build/build_out/ipro7_154_sniffer_IPRO7.bin` です。

2. **書き込みます。** 他のアプリケーションと同じです。Reef V4 では `--chip-variant IPRO7AI` と IntelProCube の `partition_cfg_2M.toml` で書き込みます。

3. **コンソールは 2,000,000 baud です**（`CONFIG_PLATFORM_UART_BAUDRATE`）。115200 で開くと文字化けしか表示されません。

4. **キャプチャします。** IPRO Workbench 0.4.0 の **IPRO → 802.15.4 Packet Capture (Wireshark)…** でプローブの UART ポートとチャネルを選び、**Start Capture**、**Stop** をクリックします。ファイルは `~/IPRO/captures/802154-ch<N>-<date>-<time>.pcapng` に保存され、Wireshark がインストールされていればそのまま開きます。IPRO Workbench 0.4.0 は SDK V2.4.1 の後にリリースされます。それまでは、アプリの README にあるキャプチャのストリーム形式（同期コード `A5 15`、CRC-16/CCITT-FALSE）をもとに、読み取りプログラムを自分で書くことができます。

</div>

| コンソールコマンド | 動作 |
|---|---|
| `sniff start [11-26]` | キャプチャを開始します（チャネルも同時に指定できます） |
| `sniff stop` | 停止して受信機をオフにします |
| `sniff ch <11-26>` | チャネルを変更します。キャプチャ中でも変更できます |
| `sniff status` | 状態を表示します |
| `sniff badfcs on\|off` | FCS エラーのフレームを保持するかどうか（デフォルトは on） |

## OpenThread（Zephyr RTOS） { #openthread }

```mermaid
flowchart TB
  A["OpenThread<br/>（Zephyr モジュール）"] --> B["Zephyr IEEE 802.15.4 ドライバー<br/>zephyr/drivers/ieee802154"]
  B --> C["802.15.4 MAC と RF のビルド済みライブラリ<br/>lib/zephyr/"]
  C --> D["IPRO7 の無線"]
```

RF ドライバーと 802.15.4 MAC はビルド済みライブラリとしてリンクされます（`components/wireless/rf/ipro7_rf/lib/zephyr/`、`components/wireless/ieee802154/lib/zephyr/`）。OpenThread は `west.yml` の許可リストに含まれる Zephyr モジュールです。

SDK は、Zephyr 自身の `samples/net/openthread/shell` 用の設定フラグメントを追加しています。

| ファイル（`zephyr/samples/ieee802154_shell/`） | 内容 |
|---|---|
| `ot.conf` | Thread 1.4、OpenThread CLI の ping 送信機能、CSL に必要な無線のタイムスタンプと時刻指定送信、スタックサイズ、RF 水晶のトリム値 |
| `csl.conf` | `ot.conf` に重ねて使用：CSL レシーバー（sleepy end device）、CSL の周期とタイムアウト、ドライバーのフレームトレース |
| `app.overlay` | `ieee802154` ノードを有効にし、デフォルトの 802.15.4 デバイスにします |

```ini title="zephyr/samples/ieee802154_shell/ot.conf（抜粋）"
CONFIG_OPENTHREAD_THREAD_VERSION_1_4=y
CONFIG_OPENTHREAD_PING_SENDER=y
CONFIG_NET_PKT_TIMESTAMP=y
CONFIG_NET_PKT_TXTIME=y
CONFIG_SOC_IPRO7_XTAL_CAPCODE=165
```

```ini title="zephyr/samples/ieee802154_shell/csl.conf（抜粋）"
CONFIG_OPENTHREAD_CSL_RECEIVER=y
CONFIG_IEEE802154_IPRO_OT_CSL_PERIOD_US=500000
CONFIG_IEEE802154_IPRO_OT_CSL_TIMEOUT_S=20
```

!!! warning "RF 水晶のトリム値はボードによって異なります"
    `ot.conf` の `CONFIG_SOC_IPRO7_XTAL_CAPCODE=165` は IPRO7 EVB で測定した値です。ほかのボードでは `ipro154 xtal` と `ipro154 cfo` で測定し、独自の値を設定してください。周波数誤差が大きいと、ほかの Thread デバイスとのリンクに悪影響が出ます。

## IPRO7 EVB で試す { #reference-apps }

Zephyr の Thread サンプルには IPRO7 EVB が必要です。Reef V4 での Thread は [Thread Border Router](#border-router) を参照してください。IPRO7 EVB では次のようにします。

<div class="ipro-steps" markdown>

1. **ワークスペースを作成する**：[Zephyr RTOS](zephyr.md#workspace) のとおりに `tools/zephyr/bootstrap.sh` と `source zephyr-workspace/env.sh` を実行します。

2. **OpenThread シェルをビルドする**（`zephyr-workspace/` で実行します。`<SDK>` は SDK ルートの絶対パスです）

    ```bash
    west build -b ipro7_evb zephyr/samples/net/openthread/shell -d build/ot -- \
        -DEXTRA_CONF_FILE=<SDK>/zephyr/samples/ieee802154_shell/ot.conf \
        -DEXTRA_DTC_OVERLAY_FILE=<SDK>/zephyr/samples/ieee802154_shell/app.overlay
    ```

    CSL レシーバーを試す場合は、`EXTRA_CONF_FILE` に `csl.conf` も追加します。

3. **書き込む**：`west flash -d build/ot` を実行します。プローブがない場合は `-- --boot shell` または `-- --boot manual` を追加します（[Zephyr RTOS](zephyr.md) を参照）。

4. **使用する**：`../tools/zephyr/monitor.sh --port /dev/cu.usbserial-XXXX`（2,000,000 baud）でコンソールを開き、`ot` コマンドで OpenThread CLI を操作します。ネットワークの形成や参加には、別の Thread デバイスまたは Border Router が必要です。

</div>

802.15.4 の生のトラフィックだけをテストする場合は、SDK の `ieee802154_shell` サンプル（Zephyr の IEEE 802.15.4 シェルとネットワークシェル）をビルドします。

```bash
west build -b ipro7_evb ../zephyr/samples/ieee802154_shell -d build/154
```

ドライバーは `ipro154` デバッグコマンドを追加します。

| コマンド | 用途 |
|---|---|
| `ipro154 stats` | ドライバーと HAL のカウンター |
| `ipro154 clk` | カーネルクロックと比較した無線クロックの速度 |
| `ipro154 cfo` | 送信元ごとの周波数オフセット、SFD 相関、RSSI |
| `ipro154 xtal` | RF 水晶のトリム値 |
| `ipro154 crc` | CRC エラーのフレームを HAL のカウンターで数える |
| `ipro154 trace` | HAL のフレームトレース（`on` / `off` / `clear` / `dump`） |

`tools/zephyr/csl_pcap.py` は、802.15.4 スニファーのキャプチャから CSL のタイミングを解析します。

## 統合前の確認事項 { #configuration }

- **RTOS**：FreeRTOS アプリケーションは `components/wireless/thread` の OpenThread を使います。最も近い同梱アプリケーションから始めてください。IPRO7 の Thread デバイスなら `ipro_thread_ftd_cli`、RCP なら `ipro7_uart_rcp`、IPRO6S の Border Router なら `ipro6s_thread_border_router` です。Zephyr RTOS では Zephyr の OpenThread を使います。製品で低消費電力、カメラ、USB、NPU も必要な場合は、まず Zephyr でのそれらの対応状況を確認してください（[Zephyr RTOS](zephyr.md)）。
- **ボード**：本リリースの Zephyr ボードは IPRO7 EVB と IPRO7AI EVK です。製品のボードには独自のボード定義が必要です。
- **低消費電力**：本リリースの Zephyr は SoC を PDS や HBN に移行させません。`csl.conf` は CSL のタイミング動作を示すもので、デバイスがスリープレベルの電流に達することを意味するものではありません。
- **RF 水晶**：ボード設計ごとに `CONFIG_SOC_IPRO7_XTAL_CAPCODE` を設定して検証してください。
- **Border Router とコミッショニング**：`ipro6s_thread_border_router` はリファレンスデザインで、Thread 認証は取得していません。本リリースの構成では Wi-Fi と Thread のネットワークパラメーターをコンソールから入力し、Wi-Fi のプロファイルを暗号化せずにフラッシュに保存します。`ipro_thread_ftd_cli` に組み込まれたネットワークキーは公開されたデモ用の値で、机上のテスト専用です。ネットワーク資格情報のプロビジョニング方法と、その安全な保存方法を計画してください。
- **リソース**：Flash と RAM の予算、永続ストレージ、エントロピーソース（`CONFIG_ENTROPY_GENERATOR`）、更新経路（MCUboot。[OTA アップデート](ota.md)を参照）を確認してください。
- **検証の順序**：まずボードのドライバー、無線リンク、IP トランスポート、セキュアストレージを検証し、次にプロトコルの統合、コミッショニング、再起動後の復旧、相互運用性を検証します。

## Matter の見通し { #matter-architecture }

Matter は、Wi-Fi、イーサネット、Thread の上で動作し、コミッショニングに BLE を使う IP アプリケーションプロトコルです。本リリースには、それぞれのトランスポートのコンポーネントがあります。FreeRTOS での IPRO6S 経由の Wi-Fi とイーサネット（[ネットワーク](networking.md)）、FreeRTOS と Zephyr での Thread（FreeRTOS には IPRO6S の Border Router もあります）、両方での BLE です。しかし、Matter スタック、コミッショニングフロー、デバイス認証証明書、Matter OTA はありません。トランスポートがそろっていても、Matter が統合されているわけではありません。Matter の計画と時期については、INTELPRO にお問い合わせください。

## 関連ドキュメント { #related }

- [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md)、[`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md)、[`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md)：Border Router 環境の 3 つのアプリケーションの詳細。
- [IPRO6S](../hardware/chips/ipro6s.md)：IPRO6S のアプリケーション、構成、書き込み。
- [Zephyr RTOS](zephyr.md)：ワークスペース、書き込み、機能と制限事項。
- [ネットワーク](networking.md)：lwIP、Reef での IPRO6S FIN カード経由の Wi-Fi、イーサネット。
- [BLE 開発](ble.md)：BLE ホストとコントローラー。
