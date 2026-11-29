---
template: home.html
title: IPRO SDK
description: "INTELPRO IPRO SDK のドキュメント。IPRO7AI Reef EVK V4.0 で BLE、LE Audio、AI、画像処理、Wi-Fi（IPRO6S FIN カード経由）のアプリケーションを、順を追ってビルド、書き込み、テストします。"
hide:
  - navigation
  - toc
hero:
  release_text: "{sdk} を {date} にリリースしました"
  release_link: reference/release-notes/
  title: "IPRO チップ向けの​組み込み SDK"
  lead: "IPRO7 と IPRO6 の両ファミリーをひとつのアーキテクチャで。FreeRTOS と Zephyr、BLE 5.4 と LE Audio、Wi-Fi、NPU によるオンデバイス AI、画像処理に対応します。"
  primary:
    text: はじめる
    link: get-started/
  download_text: SDK をダウンロード
arch:
  chips_label: チップ
  chip_link_text: チップの仕様
  default: ipro7ai
  chips:
    - { id: ipro7, name: IPRO7, sdk: V2.4.1, link: hardware/chips/ipro7/, desc: "BLE 5.4 と LE Audio、802.15.4、ISP、MJPEG を備えた RISC-V ワイヤレス SoC です。" }
    - { id: ipro7ai, name: IPRO7AI, sdk: V2.4.1, link: hardware/chips/ipro7ai/, desc: "IPRO7 に NPU とパッケージ内 PSRAM を加えた SoC で、IPRO7AI Reef EVK V4.0 に搭載されています。" }
    - { id: ipro6s, name: IPRO6S, sdk: V2.4.1, link: hardware/chips/ipro6s/, desc: "Wi-Fi と Bluetooth（LE 5.4 + BR/EDR）を内蔵した RISC-V SoC です。Reef では microSD スロットに挿す FIN Wi-Fi カードとして使います。" }
  layers:
    - name: アプリ
      items:
        - { title: サンプル, link: examples/, chips: [ipro7, ipro7ai, ipro6s], desc: "同梱の 49 個のアプリケーションです。Reef で動作する 9 個には手順ページがあり、Thread と Bluetooth Classic の 5 個には README から作成したページがあります。" }
        - { title: IPRO AI Teach, link: teach/, chips: [ipro7ai], desc: "Reef の Edge AI ファームウェアです。IPRO AI Studio を使って、ボードに画像、声紋、センサー信号を学習させます。" }
        - { title: 独自のアプリケーション, wide: true, link: tutorials/first-own-app/, chips: [ipro7, ipro7ai, ipro6s], desc: "Reef の .config のコピーから始め、その中でコンポーネントを選びます。" }
    - name: コンポーネント
      items:
        - { title: BLE ホスト, link: guides/ble/, chips: [ipro7, ipro7ai, ipro6s], desc: "Zephyr v4.4 の Bluetooth ホストで、bt_* API でプログラミングします。IPRO6S では Bluetooth Classic（SPP、A2DP、AVRCP）にも対応します。" }
        - { title: BLE コントローラー, link: guides/ble/, chips: [ipro7, ipro7ai, ipro6s], desc: "IPRO Bluetooth コントローラーのビルド済みライブラリで、接続数と機能に応じて選びます。IPRO7 は LE 5.4、IPRO6S は LE 5.4 + BR/EDR です。" }
        - { title: LE Audio / LC3, link: guides/audio/, chips: [ipro7, ipro7ai], desc: "ユニキャストとブロードキャストのオーディオに対応する BAP、CAP と LC3 コーデックです。" }
        - { title: AI ランタイム, link: guides/ai-npu/, chips: [ipro7ai], desc: "NPU 推論ランタイムと Edge AI プラットフォーム（モデルストア、入力ソース、前処理）です。" }
        - { title: カメラと ISP, link: guides/camera/, chips: [ipro7, ipro7ai], desc: "DVP カメラ、ISP、ハードウェア MJPEG で、USB ウェブカメラを構成できます。" }
        - { title: IPRO NOW, link: guides/networking/#ipro-now, chips: [ipro6s], desc: "IPRO6 のボード同士がアクセスポイントを介さず、接続もせずに Wi-Fi フレームで直接データを送ります。帯域幅は 20、10、5 MHz です。" }
        - { title: lwIP / mbedTLS, link: guides/networking/, chips: [ipro7, ipro7ai, ipro6s], desc: "TCP/IP スタックと TLS です。" }
        - { title: Wi-Fi, link: hardware/chips/ipro6s/, chips: [ipro6s], desc: "IPRO6S 内蔵の Wi-Fi です。MAC、wpa_supplicant、RF はビルド済みライブラリとして提供します。" }
        - { title: SDIO Wi-Fi ホスト, link: guides/networking/, chips: [ipro7, ipro7ai], desc: "SDIO で接続した IPRO6S（Reef では FIN カード）を通じて、IPRO7 ファミリーに Wi-Fi を提供します。" }
        - { title: Thread, link: guides/thread-matter/, chips: [ipro7, ipro7ai, ipro6s], desc: "FreeRTOS 上の OpenThread です。IPRO6S の Thread Border Router が IPRO7 を 802.15.4 の無線コプロセッサーとして使い、IPRO7 は Thread デバイスにもなります。Zephyr でも利用できます。" }
    - name: RTOS
      items:
        - { title: FreeRTOS, link: guides/architecture/, chips: [ipro7, ipro7ai, ipro6s], desc: "主な開発プラットフォームです。すべてのサンプルアプリケーションは FreeRTOS 上でビルドします。" }
        - { title: Zephyr v4.4, link: guides/zephyr/, chips: [ipro7, ipro7ai], desc: "SDK は Zephyr モジュールでもあり、ボード ipro7_evb と ipro7ai_evk を提供します（本リリースに Reef ボードはありません）。" }
    - name: BSP と HAL
      items:
        - { title: HAL とドライバー, link: reference/api/, chips: [ipro7, ipro7ai, ipro6s], desc: "周辺機能のドライバーと HAL API です。" }
        - { title: ボード設定, link: hardware/boards/reef-evk/, chips: [ipro7, ipro7ai], desc: "Reef のピン配置、電源、メモリレイアウトです。ボードは .config で選びます。" }
        - { title: 低消費電力, link: guides/low-power/, chips: [ipro7, ipro7ai], desc: "PDS スリープとウェイクアップ、リテンションの計画です。" }
migrate_from:
  - "index.html"
---

## Reef から始める { #boards }

<div class="grid cards" markdown>

-   :material-developer-board:{ .lg } **IPRO7AI Reef EVK V4.0** <span class="ipro-badge">対象ボード</span>

    ---

    OV5640 カメラ、PDM マイク、ヘッドセットジャックとスピーカー、microSD スロット、RGB LED、Raspberry Pi 形式の 40 ピンヘッダーを備えた IPRO7AI 開発ボードです。このサイトの手順はすべてこのボード向けに書かれています。

    <span class="ipro-tag">IPRO7AI</span> <span class="ipro-tag">OV5640</span> <span class="ipro-tag">PDM マイク</span> <span class="ipro-tag">DAC スピーカー</span> <span class="ipro-tag">microSD</span>

    [仕様とクイックスタート](hardware/boards/reef-evk.md)

-   :material-brain:{ .lg } **IPRO AI Teach**

    ---

    Edge AI ファームウェア `ipro_reef_teach` を書き込み、IPRO AI Studio でデータを収集して学習させ、モデルをボードに戻して配置します。画像分類、話者認識、センサー分類に対応します。

    <span class="ipro-tag">NPU</span> <span class="ipro-tag">画像</span> <span class="ipro-tag">声紋</span> <span class="ipro-tag">センサー</span>

    [全体の流れ](teach/index.md)

-   :material-wifi:{ .lg } **Wi-Fi と RTSP**

    ---

    IPRO6S FIN カードを microSD スロットに挿し、SDIO 経由で Wi-Fi に接続して、カメラ映像を RTSP で配信します。

    <span class="ipro-tag">IPRO6S</span> <span class="ipro-tag">Wi-Fi</span> <span class="ipro-tag">RTSP</span>

    [手順付きのチュートリアル](tutorials/wifi-rtsp.md)

</div>

SDK には IPRO7 EVB、IPRO7AI EVK、IPRO6S EVK 向けのアプリケーションも含まれており、[サンプル](examples/index.md#other-boards) に一覧があります。これらのボードについては INTELPRO にお問い合わせください。

## 3 ステップで始める { #quick-start }

初めての場合は、[ゼロから始める](get-started/from-zero.md)の 1 ページを順に進めてください。IPRO Workbench を使うので、コマンドを覚える必要はありません。コマンドラインに慣れている場合は、次の 3 ステップがすべてです。

<div class="ipro-quickstart" markdown>

<div class="ipro-steps" markdown>

1. **ホストの準備**：RISC-V ツールチェーン 14.2.1 と IntelProCube 0.7.0.1 を GitHub からダウンロードし、CMake 3.15 以降、GNU make、Python 3.8 以降をインストールしてから、リリースページから SDK V2.4.1 をダウンロードします。[インストール](get-started/index.md)
2. **出荷時ファームウェアのビルド**：SDK ルートで `make -C apps/platform/ipro7ai_reef_demo` を実行します。イメージは `build/build_out/ipro7ai_reef_demo_IPRO7.bin` です。
3. **書き込みとセルフテスト**：SW1 を押したまま SW2 を押してダウンロードモードに入り、IntelProCube で書き込んで `[All Success]` を確認します。U6 のコンソール（115200 baud）で `reef selftest` と入力し、LED、スピーカー、SD カード、カメラが順にチェックを通過することを確認します。[詳しい手順](get-started/first-app-freertos.md)

</div>

<div class="ipro-term" data-typing>
<div class="ipro-term__bar"><span></span><span></span><span></span><em>IPRO7AI Reef EVK</em></div>
<pre><code><span class="ln c"># 出荷時ファームウェアをビルド</span>
<span class="ln"><span class="p">$ </span><span class="cmd">make -C apps/platform/ipro7ai_reef_demo</span></span>
<span class="ln c"># 書き込み（IntelProCube のディレクトリで実行）</span>
<span class="ln"><span class="p">$ </span><span class="cmd">./ipro_iot_tool_macos --chipname ipro7 --chip-variant IPRO7AI ...</span></span>
<span class="ln ok">[All Success]</span>
<span class="ln c"># リセット後、U6 のコンソール（115200 baud）で</span>
<span class="ln o">  IPRO7AI Reef carrier demo</span>
<span class="ln o">shell ready - `reef`, `led`, `btn`, `spk`, `mic`, `sd`, ...</span>
<span class="ln"><span class="p">ipro /&gt; </span><span class="cmd">reef selftest</span></span>
<span class="ln o">[1/4] RGB LED: red, green, blue</span>
<span class="ln o">[2/4] speaker: 1 kHz, 300 ms, 20%</span>
<span class="ln o">[3/4] SD slot: empty, supply on</span>
<span class="ln o">[4/4] camera bus: __rti_name_ov5640 at 0x3C</span>
<span class="ln ok">done - keys: press any and run `btn status`</span></code></pre>
</div>

</div>

## その他のリソース { #resources }

<div class="ipro-links" markdown>

- [:material-monitor-dashboard: **IPRO Workbench**](workbench/index.md)<br>IPRO の開発環境。ツールのセットアップ、ビルド、書き込み、モニター、デバッグをひとつのウィンドウで行えます
- [:material-brain: **IPRO AI Teach**](teach/index.md)<br>IPRO AI Studio をインストールし、Edge AI ファームウェアを書き込んで、Reef に画像、声紋、センサー信号を学習させます
- [:material-school-outline: **チュートリアル**](tutorials/index.md)<br>ビルドと書き込み、最初のアプリケーション、テスト、BLE、LE Audio、ウェブカメラ、Wi-Fi
- [:material-view-grid-outline: **サンプル**](examples/index.md)<br>同梱の 49 個のアプリケーション。Reef で動作する 9 個には手順があります
- [:material-code-tags: **API リファレンス**](reference/api/index.md)<br>プラットフォーム、HAL、BLE コントローラー、AI ランタイムのインターフェース
- [:material-console: **ツールのコマンドライン**](reference/tools.md)<br>ビルドスクリプト、書き込み、シリアルコンソール、OTA、Teach ツール
- [:material-help-circle-outline: **よくある質問**](reference/faq.md)<br>ビルド、書き込み、BLE、ネットワークに関するよくある質問

</div>

## V2.4 の新機能 { #whats-new }

- **V2.4.1：IPRO NOW と IPRO6M EVK**。IPRO6 のボード同士がアクセスポイントを介さずに直接データを送る [IPRO NOW](guides/networking.md#ipro-now)、IPRO6M EVK の画像伝送 `ipro6m_evk_imagelink`（カメラから LCD まで 30 fps）、ベンチキット `ipro6m_evk_bench`、ボードライブラリ。
- **V2.4.1：IPRO Workbench 向けの新しいツール**。[802.15.4 パケットキャプチャ](guides/thread-matter.md#sniffer) `ipro7_154_sniffer` と[辞書式ログ](reference/debugging.md#dictionary-log)。コンピューター側の画面は IPRO Workbench 0.4.0 が提供します。IPRO Workbench 0.4.0 は本リリースの後にリリースされます。
- **V2.4.1 の修正**：IPRO7 のセキュリティエンジン（secp256k1 署名、ECDH、TRNG、べき剰余、SHA、GCM）、USB、シェル、低消費電力からのウェイクアップ、IPRO6 の Wi-Fi。
- **V2.4.0：FreeRTOS で Thread**。OpenThread をソースコードで同梱しました。`ipro6s_thread_border_router` が IPRO6S EVK で Thread 1.4 ネットワークを Wi-Fi に接続します。1 台の Reef V4 がその無線コプロセッサー `ipro7_uart_rcp` を、もう 1 台が Thread デバイス `ipro_thread_ftd_cli` を実行します。[Thread Border Router](guides/thread-matter.md#border-router) を参照してください。
- **IPRO6S の Bluetooth Classic**：IPRO6S の Bluetooth コントローラー（LE 5.4 + BR/EDR）をビルド済みライブラリで提供し、IPRO7 と同じ Zephyr v4.4 ホストで使います。サンプルは `ipro6s_bt_spp`（Serial Port Profile）と `ipro6s_bt_a2dp_sink`（AVRCP 対応の A2DP スピーカー）です。[IPRO6S の Bluetooth Classic](guides/ble.md#ipro6s-btdm) を参照してください。
- **IPRO6S の Wi-Fi と iperf の修正**：Wi-Fi MAC のアソシエーション、送信、リンク断の修正と、iperf の TCP と UDP の修正。IPRO6S アプリケーションはビルドし直してください。
- V2.4.0 で追加した Thread と Bluetooth Classic のサンプルはビルドのみで確認しており、まだボードでは動かしていません。
- **49 個のアプリケーション**：IPRO7 用 41 個、IPRO6 シリーズ用 8 個。その他の内容は[リリースノート](reference/release-notes.md#v2-4-1)にあります。V2.4.0 と V2.3 の新機能もそちらにまとめています。
