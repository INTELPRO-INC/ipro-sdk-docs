---
title: "ゼロから始める"
description: 新しいコンピューターと IPRO7AI Reef EVK V4.0 を用意し、このページに沿って IPRO Workbench をインストールし、SDK V2.4.1 を用意し、出荷時ファームウェアを書き込んでセルフテストを通し、さらに最初の自分のアプリケーションを作成、変更、実行します。
---

# ゼロから始める

このページは、「はじめに」と「IPRO Workbench」の 2 つの章の必須手順を 1 本の流れにまとめたものです。何もインストールされていないコンピューターから始めて、Reef で出荷時ファームウェアが動作し、自分のアプリケーションもボード上でメッセージを表示するところまで進めます。ダウンロード時間を除いて約 30 分です。

各ステップには、**何をするか**、**どこをクリックするか、どのコマンドを入力するか**、そして正しくできたときに**何が表示されるか**を書いています。表示されない場合は、まずそのステップの説明を確認し、次にページ末尾の[つまずいたときは](#troubleshooting)を参照してください。

!!! abstract "このページを終えると、次のものがそろいます"
    - IPRO Workbench 0.3.0 と、それがインストールする RISC-V ツールチェーンと書き込みツール IntelProCube
    - IPRO SDK V2.4.1
    - 出荷時ファームウェア `ipro7ai_reef_demo` が動作し、`reef selftest` を通過した Reef
    - 自分のアプリケーション `my_app`：コードを 1 行変更し、Reef で実行したもの

## 0. 準備 { #prepare }

| 用意するもの | 説明 |
|---|---|
| IPRO7AI Reef EVK V4.0 | シルク印刷「IPRO7AI REEF EVK V4.0」。INTELPRO から入手します |
| IPRO Debug Probe とケーブル | プローブは Reef のコンソールと書き込み用のピンに接続し、ボードを自動的にダウンロードモードにすることもできます。ケーブルは両端のピン順が逆になっている必要があります（プローブのピン n を U6 のピン 7 − n に接続）。INTELPRO から入手します |
| USB ケーブル 2 本 | 1 本は Reef への給電用の USB-C、もう 1 本はプローブをコンピューターに接続するためのものです。どちらもデータ通信に対応している必要があり、充電専用のケーブルは使えません |
| コンピューター | Apple シリコンの Mac（ツールチェーンには macOS 26 以降が必要）、または Windows 11（x64）。GitHub にアクセスでき、約 4 GB のディスク容量が必要です |
| オプション | OV5640 FLEX-24 カメラモジュール、microSD カード、8 Ω スピーカー（J_SPK に接続）。セルフテストで使いますが、なくてもこのページは最後まで進められます |

Linux や Intel プロセッサーの Mac を使う場合、またはすべてターミナルで進めたい場合は、[コマンドライン版](#command-line)を参照してください。

## 1. IPRO Workbench をインストールする { #install }

<div class="ipro-steps" markdown>

1. **インストーラーをダウンロードします。** IPRO Workbench 0.3.0 のリリースページ <https://github.com/INTELPRO-INC/ipro-workbench/releases/tag/v0.3.0> からダウンロードします。

    | システム | インストーラー | サイズ |
    |---|---|---|
    | macOS（Apple シリコン） | [`IPRO-Workbench-0.3.0-mac-arm64.dmg`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.3.0/IPRO-Workbench-0.3.0-mac-arm64.dmg) | 201 MB |
    | Windows 11（x64） | [`IPRO-Workbench-0.3.0-win-x64.exe`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.3.0/IPRO-Workbench-0.3.0-win-x64.exe) | 161 MB |

2. **ファイルを検証し**、ダウンロードが破損していないことを確認します。

    === "macOS"

        「ターミナル」で、ダウンロードフォルダーにて次を実行します。

        ```bash
        shasum -a 256 IPRO-Workbench-0.3.0-mac-arm64.dmg
        ```

        **期待される結果**：`95c76b8e3e677299f42d7e167b6cffdb08a6093707883150e81e268887c53c5d`

    === "Windows"

        PowerShell で、ダウンロードフォルダーにて次を実行します。

        ```powershell
        (Get-FileHash .\IPRO-Workbench-0.3.0-win-x64.exe -Algorithm SHA256).Hash
        ```

        **期待される結果**：`F4F9FFEF22DD4DDB874E70E7BB407680751AD6677F395CE6C39179401E145BC5`

    値が異なる場合は、もう一度ダウンロードしてください。

3. **インストールして開きます。**

    === "macOS"

        dmg を開き、**IPRO Workbench** を「アプリケーション」フォルダーにドラッグして、「アプリケーション」から開きます。初めて開いたときに、macOS が開発元を検証できないと表示した場合は、「システム設定 → プライバシーとセキュリティ」を開き、下にスクロールして IPRO Workbench の項目で **このまま開く** をクリックし、もう一度開きます。

    === "Windows"

        インストーラーをダブルクリックします。「Windows によって PC が保護されました」と表示された場合は、**詳細情報** をクリックし、名前が IPRO-Workbench であることを確認して **実行** をクリックします。インストール対象には現在のユーザーのみを選び、**Install**、**Finish** をクリックしてから、スタートメニューから開きます。

    **期待される結果**：IPRO Workbench のウィンドウが表示され、中央に IPRO Home、左側の IPRO サイドバーに **Applications**、**Board**、**Environment** の 3 つの領域があります。

</div>

## 2. 開発環境を整える { #environment }

<div class="ipro-steps" markdown>

1. **（macOS のみ）先に Apple のコマンドラインツールと 2 つのビルドツールをインストールします。** 「ターミナル」で次を実行します。インストール済みのものは自動的にスキップされます。

    ```bash
    xcode-select --install
    brew install cmake ninja
    ```

    `brew` コマンドがない場合は、先に <https://brew.sh> の 1 行のコマンドで Homebrew をインストールします。

2. **IPRO Home のバナーにある Fix Environment をクリックします。** IPRO Workbench が、ツールチェーンや IntelProCube など不足している項目を GitHub からダウンロードしてインストールします（Windows では CMake、Ninja、Python も含みます）。

    **期待される結果**：下部の **Output** パネルが **IPRO Setup** に切り替わり、各項目のダウンロードとインストールが 1 つずつ表示されます。一般的なネットワーク環境では約 2 分かかります。完了すると、サイドバーの **Environment** のすべての行に緑のチェックマークが付きます。

3. **kconfiglib をインストールします。** **Python (menuconfig)** の行に kconfiglib がないと表示された場合は、ターミナルで次を実行してから、**Environment** 上部の **Check Again** をクリックします。

    === "macOS"

        ```bash
        python3 -m pip install kconfiglib
        ```

    === "Windows"

        ```powershell
        python -m pip install kconfiglib windows-curses
        ```

</div>

まだ赤い項目がある場合は、その行にマウスポインターを合わせて説明を確認してください。よくあるものは [IPRO Workbench のインストール：トラブルシューティング](../workbench/install.md#troubleshooting)にまとめています。

## 3. GitHub から SDK V2.4.1 をインストールする { #sdk }

<div class="ipro-steps" markdown>

1. **IPRO Home で Install SDK from GitHub… をクリックし**、一覧から **IPRO-SDK-V2.4.1**（説明欄に「latest」と表示されます）を選択します。

    **期待される結果**：下部の **Output** の **IPRO Setup** にダウンロードと展開の様子が表示され、完了すると「Installed IPRO-SDK-V2.4.1 in ….」という通知が表示されます。SDK はホームフォルダーの `IPRO/SDK/IPRO-SDK-V2.4.1` にあります。

2. **通知の Open SDK をクリックします。**

    **期待される結果**：サイドバーの **Applications** に、SDK 内のアプリケーションがカテゴリー別に一覧表示されます。

3. **SDK をすでに自分でダウンロードしている場合**は、インストールし直す必要はありません。IPRO Home で **Open SDK…** をクリックし、展開した `IPRO-SDK-V2.4.1` フォルダーを選択します。

</div>

## 4. Reef を接続する { #connect }

<div class="ipro-steps" markdown>

1. **スイッチを設定します。** SW7 を **CAM**（カメラに電源が供給されます）、SW8 を **PWR** にします。スイッチの位置は [IPRO7AI Reef EVK：スイッチとジャンパー](../hardware/boards/reef-evk.md#jumpers)を参照してください。

2. **ケーブルでプローブの CN_UART を Reef の U6 に接続します**（ボードの電源はまだ入れません）。

    !!! warning "ケーブルの向き"
        必ず両端のピン順が逆になったケーブルを使ってください。ピン順が同じケーブルでは UART と制御線が誤ったピンにつながり、プローブの 3.3 V が U6 の RESET にかかります。接続方法は [IPRO7AI Reef EVK：デバッグコネクター U6](../hardware/boards/reef-evk.md#debug-connector)を参照してください。

3. **2 本の USB ケーブルを接続します。** プローブをコンピューターに、Reef の USB-C をコンピューターまたは USB 充電器に接続します。

    **期待される結果**：Reef の緑色の電源 LED（LED2）が点灯します。サイドバーの **Board** に **IPRO Debug Probe** と 2 つのポートが表示されます。例えば macOS では `UART cu.usbmodemXXXX · CCI cu.usbmodemYYYY`、Windows では `UART COM5 · CCI COM6` です。ツールバーに琥珀色で「no probe」と表示される場合は、別の USB ケーブルに替え、できるだけハブを介さずにコンピューターに直接接続します。

</div>

## 5. 出荷時ファームウェアを書き込む { #reef-demo }

<div class="ipro-steps" markdown>

1. **アプリケーションを選択します。** サイドバーの **Applications** の検索ボックスに `reef_demo` と入力し、**ipro7ai_reef_demo** をクリックします。

    **期待される結果**：ツールバーとステータスバーの両方に `ipro7ai_reef_demo` と表示されます。

2. **IPRO Home で Build, Flash and Monitor をクリックします**（macOS では `Cmd+Alt+R`、Windows では `Ctrl+Alt+R`）。プローブが Reef を自動的にダウンロードモードにするため、ボードのボタンを押す必要はありません。

    **期待される結果**（この順に表示されます）：

    1. **Output** の **IPRO Build** にコンパイルの過程が表示され、最後にメモリ使用量が一覧表示されます。V2.4.1 でビルドした場合は次のとおりです。

        ```text
                   flash:      250192 B         1 MB     23.86%
                   psram:       45376 B         8 MB      0.54%
                   ocram:       32144 B       256 KB     12.26%
                  hbnram:        2460 B         4 KB     60.06%
        ```

    2. **IPRO Flash** に書き込みの進行状況が表示され、最後の行は `[All Success]` になります。
    3. 下に **IPRO Monitor** が開き、Reef が再起動します。RGB LED が青色で 1 回ゆっくり明滅して消え、起動メッセージが表示されます（抜粋）。

        ```text
        I (…) REEF:   IPRO7AI Reef carrier demo
        I (…) REEF:   UART0 TX=20 RX=21  RGB=G24  SPK_EN=G25(hi)
        ...
        I (…) REEF: shell ready - `reef`, `led`, `btn`, `spk`, `mic`, `sd`, `fin`, `cam`, `hp`
        ```

</div>

いずれかのステップが失敗すると、IDE はそのステップで停止し、**Retry**、**Select Port** などのボタンとともに説明を表示します。

## 6. セルフテスト { #selftest }

<div class="ipro-steps" markdown>

1. **IPRO Monitor で Enter キーを 1 回押します。**

    **期待される結果**：`ipro />` プロンプトが表示されます。

2. **`reef selftest` と入力して Enter キーを押します。** 約 3 秒以内に LED が赤、緑、青と順に点灯し、スピーカーから 1 kHz の短いトーンが鳴ります。

    **期待される結果**（OV5640 を装着し、SD カードを挿していない場合）：

    ```text
    ipro />reef selftest
    [1/4] RGB LED: red, green, blue
    [2/4] speaker: 1 kHz, 300 ms, 20%
    [3/4] SD slot: empty, supply on
    [4/4] camera bus: __rti_name_ov5640 at 0x3C
    done - keys: press any and run `btn status`
    ```

    カメラを接続していない場合は 4 行目が `no sensor`、SD カードを挿している場合は 3 行目が `something seated` になりますが、どちらも正常です。

3. **ボタンを押します。** SW3、SW4、SW5、SW1（BOOT）を順に押すと、RGB LED がそれぞれ赤、緑、青、白に点灯します。

</div>

これで、コンピューター、プローブ、ボードがすべて正常であることを確認できました。出荷時ファームウェアのその他のコマンド（`led`、`mic`、`cam`、`sd` など）については、[最初の FreeRTOS アプリケーション：出荷時ファームウェアのコマンド](first-app-freertos.md#commands)を参照してください。

## 7. 自分のアプリケーションを作成する { #own-app }

<div class="ipro-steps" markdown>

1. **新しいアプリケーションを作成します。** **Applications** 一覧の上にある **+**（**New Application…**）をクリックします。**Start from** で **Hello World for a board** を、**Board** で **IPRO7AI Reef** を選択し、名前に `my_app` と入力します。カテゴリーは `user` のままにして、**Create** をクリックします。

    名前に使用できるのは英小文字、数字、アンダースコアだけで、先頭は英字にする必要があります。

    **期待される結果**：一覧に `user/my_app` が表示されて現在のアプリケーションになり、エディターでその `main.c` が開きます。

2. **一度実行します。** **Build, Flash and Monitor** をクリックします。

    **期待される結果**：IPRO Monitor に `I (…) APP: Hello from my_app` と表示されます。

3. **コードを 1 行変更します。** `main.c` で `cmd_hello` 関数を見つけ、出力する文字列を自分の文字列に変えます。

    ```c title="apps/user/my_app/main.c"
    static int cmd_hello(int argc, char **argv)
    {
        (void)argc;
        (void)argv;
        IPRO_LOGI(TAG, "Hello, Reef!");   /* 元は "Hello from my_app" */
        return 0;
    }
    ```

    ファイルを保存し（`Cmd+S`／`Ctrl+S`）、もう一度 **Build, Flash and Monitor** をクリックします。

4. **変更がボードに反映されたことを確認します。** Reef が起動したら、IPRO Monitor で `hello` と入力します。

    **期待される結果**：

    ```text
    ipro />hello
    I (…) APP: Hello, Reef!
    ```

</div>

これで完了です。`my_app` は SDK の `apps/user/my_app` にあり、以降の開発はここから始めます。機能の追加、**Settings (Kconfig)…** によるコンポーネントの有効化と無効化、**Pin Configuration…** による GPIO の割り当てについては、[アプリケーションの開発](../workbench/develop.md)を参照してください。

## コマンドライン版（Workbench を使わない） { #command-line }

macOS（Apple シリコン、macOS 26 以降）と Linux（x86-64）では、すべての作業をターミナルで行えます。コマンドはすべて同じフォルダー（例：ホームフォルダー）で実行します。接続とセルフテストは、上の[ステップ 4](#connect) と[ステップ 6](#selftest) と同じです。

<div class="ipro-steps" markdown>

1. **ビルドツールをインストールします。**

    === "macOS"

        ```bash
        xcode-select --install
        brew install cmake python3
        ```

    === "Linux"

        ```bash
        sudo apt update
        sudo apt install -y cmake make python3 libgmp10 libmpfr6 libmpc3
        ```

2. **SDK、ツールチェーン、IntelProCube をダウンロードして検証します。**

    === "macOS"

        ```bash
        curl -LO https://github.com/INTELPRO-INC/IPRO-SDK/releases/download/IPRO-SDK-V2.4.1/IPRO-SDK-V2.4.1.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-toolchain/releases/download/v14.2.1-20240816/IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-cube/releases/download/v0.7.0.1/IntelProCube-0.7.0.1-macos-arm64.tar.gz
        shasum -a 256 IPRO-SDK-V2.4.1.tar.gz IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz IntelProCube-0.7.0.1-macos-arm64.tar.gz
        ```

        **期待される結果**：

        ```text
        c491e0c80599eaaf2d256a2d20a397ced11410472e5fc2f2eb08b7fc0c027df9  IPRO-SDK-V2.4.1.tar.gz
        f0ec4296eab0db543eb0589c7b0de8e929115afc65e13d7019c47aa7c5fdd03e  IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz
        c3a8bf7eca2a48c3f9bf40c3241ddf6aec5155688f2a92f40a84cc47f7633bc4  IntelProCube-0.7.0.1-macos-arm64.tar.gz
        ```

    === "Linux"

        ```bash
        curl -LO https://github.com/INTELPRO-INC/IPRO-SDK/releases/download/IPRO-SDK-V2.4.1/IPRO-SDK-V2.4.1.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-toolchain/releases/download/v14.2.1-20240816/IPRO-toolchain-linux-x64-14.2.1-20240816.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-cube/releases/download/v0.7.0.1/IntelProCube-0.7.0.1-linux-x64.tar.gz
        sha256sum IPRO-SDK-V2.4.1.tar.gz IPRO-toolchain-linux-x64-14.2.1-20240816.tar.gz IntelProCube-0.7.0.1-linux-x64.tar.gz
        ```

        **期待される結果**：

        ```text
        c491e0c80599eaaf2d256a2d20a397ced11410472e5fc2f2eb08b7fc0c027df9  IPRO-SDK-V2.4.1.tar.gz
        358484fd764a4398c16c0096a93a04d16145c31aba7d8607592ea123b54caaf9  IPRO-toolchain-linux-x64-14.2.1-20240816.tar.gz
        efc5765ca402d0af00b42489dd61a74481531875b871517af5c0bca9d7387df9  IntelProCube-0.7.0.1-linux-x64.tar.gz
        ```

    いずれかの値が一致しない場合は、そのファイルをもう一度ダウンロードしてください。ツールチェーンはサイズが大きく、macOS 版は 375 MB、Linux 版は 1.3 GB です。

3. **展開します。** ツールチェーンは `/opt/toolchain` に置き（SDK はデフォルトで `/opt/toolchain/riscv_ipro7/` からコンパイラーを探します。`sudo` はログインパスワードを尋ねます）、IntelProCube は `~/ipro` に置きます。

    === "macOS"

        ```bash
        tar xzf IPRO-SDK-V2.4.1.tar.gz
        sudo mkdir -p /opt/toolchain
        sudo tar xzf IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz -C /opt/toolchain
        mkdir -p ~/ipro
        tar xzf IntelProCube-0.7.0.1-macos-arm64.tar.gz -C ~/ipro
        /opt/toolchain/riscv_ipro7/bin/riscv64-unknown-elf-gcc --version | head -1
        ```

    === "Linux"

        ```bash
        tar xzf IPRO-SDK-V2.4.1.tar.gz
        sudo mkdir -p /opt/toolchain
        sudo tar xzf IPRO-toolchain-linux-x64-14.2.1-20240816.tar.gz -C /opt/toolchain
        mkdir -p ~/ipro
        tar xzf IntelProCube-0.7.0.1-linux-x64.tar.gz -C ~/ipro
        /opt/toolchain/riscv_ipro7/bin/riscv64-unknown-elf-gcc --version | head -1
        ```

    **期待される結果**：最後の行が `riscv64-unknown-elf-gcc` で始まり、バージョンは 14.2.1 です。ブラウザーでダウンロードした macOS 用のファイルは、展開する前に `xattr -d com.apple.quarantine <ファイル名>` を実行してください。実行しないと、macOS が中のプログラムをブロックします。

4. **出荷時ファームウェアをビルドします。**

    ```bash
    cd IPRO-SDK-V2.4.1
    ./build_freertos.sh ipro7ai_reef_demo
    ```

    **期待される結果**（時間とパスはコンピューターによって異なります）：

    ```text
    Project: ipro7ai_reef_demo  (platform/ipro7ai_reef_demo)

    → Building ipro7ai_reef_demo...
    ✓ Build succeeded (9s)
      Binary: <SDK>/apps/platform/ipro7ai_reef_demo/build/build_out/ipro7ai_reef_demo_IPRO7.bin (244 KB)
    ```

5. **プローブのコンソールのシリアルポートを確認します。** プローブと Reef を接続したら（[ステップ 4](#connect)）、次を実行します。

    === "macOS"

        ```bash
        ls /dev/cu.usbmodem*
        ```

        **期待される結果**：2 つの名前が表示されます。末尾が `02` のものがコンソールで、以下では `/dev/cu.usbmodemXXXX` と書きます。

    === "Linux"

        ```bash
        ls /dev/ttyACM*
        ```

        **期待される結果**：2 つの名前が表示されます。通常は番号の小さい方がコンソールです（他に USB シリアルデバイスがなければ `/dev/ttyACM0`）。次のステップの書き込みがハンドシェイクの段階で止まる場合は、もう一方を使います。シリアルポートを開くときに `Permission denied` と表示される場合は、`sudo usermod -aG dialout $USER` を実行してから、ログインし直します。

6. **書き込みます。** IntelProCube のフォルダーで実行します。IntelProCube 0.7.0.1 はプローブを介して Reef を自動的にダウンロードモードにします。

    === "macOS"

        ```bash
        cd ~/ipro/IntelProCube
        ./ipro_iot_tool_macos --chipname ipro7 --chip-variant IPRO7AI \
            --port /dev/cu.usbmodemXXXX --baudrate 921600 \
            --pt chips/ipro7/partition/partition_cfg_2M.toml \
            --firmware ~/IPRO-SDK-V2.4.1/apps/platform/ipro7ai_reef_demo/build/build_out/ipro7ai_reef_demo_IPRO7.bin
        ```

    === "Linux"

        ```bash
        cd ~/ipro/IntelProCube
        ./ipro_iot_tool_linux --chipname ipro7 --chip-variant IPRO7AI \
            --port /dev/ttyACM0 --baudrate 921600 \
            --pt chips/ipro7/partition/partition_cfg_2M.toml \
            --firmware ~/IPRO-SDK-V2.4.1/apps/platform/ipro7ai_reef_demo/build/build_out/ipro7ai_reef_demo_IPRO7.bin
        ```

    SDK をホームフォルダー以外に展開した場合は、`~/IPRO-SDK-V2.4.1` をその場所に置き換えてください。

    **期待される結果**：最後の行が `[All Success]` です。ツールは書き込みに失敗しても終了コード 0 で終了するため、この行だけで判断します。

7. **コンソールを開いてセルフテストを行います。** 同じシリアルポートを 115200 baud で開き、Reef の SW2（RESET）を 1 回押します。起動メッセージが表示されたら `reef selftest` と入力します。結果は[ステップ 6](#selftest) と同じです。

    === "macOS"

        ```bash
        screen /dev/cu.usbmodemXXXX 115200
        ```

        終了するには、++ctrl+a++ を押してから ++k++ を押し、`y` と答えます。

    === "Linux"

        ```bash
        picocom -b 115200 /dev/ttyACM0
        ```

        終了するには、++ctrl+a++ を押してから ++ctrl+x++ を押します。`picocom` がない場合は `sudo apt install picocom` でインストールします。

</div>

コマンドラインで自分のアプリケーションを作成する方法は、[最初の独自アプリケーションを作る](../tutorials/first-own-app.md)を参照してください。Windows で Workbench を使わない場合は Online Setup を使います。[Windows のセットアップと VS Code](windows.md) を参照してください。

## つまずいたときは { #troubleshooting }

| 症状 | 原因 | 対処 |
|---|---|---|
| macOS が開発元を検証できないと表示する | インストーラーに Apple の署名がない | 「システム設定 → プライバシーとセキュリティ」で **このまま開く** をクリックします |
| 「Windows によって PC が保護されました」と表示される | インストーラーに Microsoft の署名がない | **詳細情報** → **実行** をクリックします |
| **Environment** の CMake またはビルドプログラムが赤い（macOS） | macOS のビルドツールは IDE がインストールしない | `xcode-select --install` と `brew install cmake ninja` を実行し、**Check Again** をクリックします |
| **Python (menuconfig)** が赤い | kconfiglib がない | [ステップ 2](#environment) に従ってインストールし、**Check Again** をクリックします |
| ツールバーに琥珀色で「no probe」と表示される | コンピューターが IPRO Debug Probe を見つけられない | データ通信に対応した別の USB ケーブルに替え、コンピューターに直接接続します |
| 緑色の電源 LED（LED2）が点灯しない | Reef に電源が供給されていない | Reef には USB-C からのみ電源を供給できます。ケーブルか電源を替えます |
| 書き込みがハンドシェイクの段階で止まり、`[All Success]` が表示されない | ボードがダウンロードモードになっていないか、別のプログラムがシリアルポートを使っている | シリアルポートを開いている他のプログラムを閉じます。手動でダウンロードモードに入るには、SW1（BOOT）を押したまま SW2（RESET）を 1 回押して SW1 を離し、もう一度書き込みます |
| 書き込みは成功したがモニターに何も表示されない | ボードがまだダウンロードモードにあるか、ケーブルの向きが逆 | SW2 を 1 回押します。ケーブルの両端のピン順が逆になっていることを確認します |
| 文字化けする | ボーレートが 115200 ではない | 115200、8N1 で開き直します |
| `[4/4] camera bus: no sensor` | カメラが未接続か、ケーブルが正しく挿さっていないか、SW7 が CAM になっていない | USB-C を抜いてからカメラのケーブルを挿し直します。SW7 を CAM にします |
| `hello` と入力しても `Hello from my_app` と表示される | ボードが変更前のファームウェアを実行している | `main.c` を保存したことを確認し、もう一度 **Build, Flash and Monitor** をクリックします |

その他の問題については、[IPRO Workbench のトラブルシューティング](../workbench/troubleshooting.md)と[書き込みとシリアルコンソール](flash-and-monitor.md#troubleshooting)を参照してください。

## 次のステップ { #next-steps }

- [ビルドと書き込みの流れ](../tutorials/build-and-flash.md)：コードを変更し、ビルド、書き込みをしてコンソールを確認する日常の流れ。
- [アプリケーションのテスト](../tutorials/testing.md)：自分のアプリケーションをホストとボードでテストします。
- [最初の BLE アプリケーション](../tutorials/first-ble-app.md)：Reef にアドバタイズさせ、スマートフォンから接続します。
- [IPRO AI Teach](../teach/index.md)：プログラミングなしで、Reef に画像、声紋、センサー信号を学習させます。
- [IPRO7AI Reef EVK](../hardware/boards/reef-evk.md)：ボードのスイッチ、ピン、拡張ヘッダー。
