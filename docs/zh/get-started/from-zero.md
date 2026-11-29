---
title: "從 0 開始（懶人包）"
description: 一台新電腦加一塊 IPRO7AI Reef EVK V4.0，照這一頁做：安裝 IPRO Workbench、裝好 SDK V2.4.1、燒錄開箱韌體並通過自我檢查，再建立、修改並執行自己的第一個應用程式。
---

# 從 0 開始（懶人包）

這一頁把「開始使用」與「IPRO Workbench」兩章的必要步驟濃縮成一條路線：從一台什麼都還沒裝的電腦，到 Reef 跑起開箱韌體、你自己的應用程式也在板子上印出訊息。下載時間另計，約 30 分鐘。

每一步都寫了**要做什麼**、**按哪裡或打什麼指令**，以及做對時**應該看到**什麼。沒看到時，先看那一步的說明，再看頁尾的[卡關速查](#troubleshooting)。

!!! abstract "做完這一頁，你會有"
    - IPRO Workbench 0.3.0，以及它替你裝好的 RISC-V 工具鏈與燒錄工具 IntelProCube
    - IPRO SDK V2.4.1
    - 一塊執行開箱韌體 `ipro7ai_reef_demo`、通過 `reef selftest` 的 Reef
    - 你自己的應用程式 `my_app`：改過一行程式，在 Reef 上執行

## 0. 準備 { #prepare }

| 要準備 | 說明 |
|---|---|
| IPRO7AI Reef EVK V4.0 | 絲印「IPRO7AI REEF EVK V4.0」，向 INTELPRO 取得 |
| IPRO Debug Probe 與排線 | 探棒連接 Reef 的主控台與燒錄腳位，並且能自動讓板子進入下載模式。排線兩端的腳序要對調（探棒第 n 腳接 U6 第 7 − n 腳）。向 INTELPRO 索取 |
| 兩條 USB 線 | 一條 USB-C 給 Reef 供電，一條把探棒接到電腦。兩條都要能傳資料，不能是只能充電的線 |
| 電腦 | Apple 晶片的 Mac（工具鏈需要 macOS 26 以上），或 Windows 11（x64）。要能連上 GitHub，約 4 GB 磁碟空間 |
| 選用 | OV5640 FLEX-24 相機模組、microSD 卡、8 Ω 喇叭（接 J_SPK）。自我檢查會用到；沒有也能做完這一頁 |

用 Linux、Intel 晶片的 Mac，或想全部用終端機完成的人，改看[命令列版](#command-line)。

## 1. 安裝 IPRO Workbench { #install }

<div class="ipro-steps" markdown>

1. **下載安裝檔**，從 IPRO Workbench 0.3.0 的發行頁 <https://github.com/INTELPRO-INC/ipro-workbench/releases/tag/v0.3.0>：

    | 系統 | 安裝檔 | 大小 |
    |---|---|---|
    | macOS（Apple 晶片） | [`IPRO-Workbench-0.3.0-mac-arm64.dmg`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.3.0/IPRO-Workbench-0.3.0-mac-arm64.dmg) | 201 MB |
    | Windows 11（x64） | [`IPRO-Workbench-0.3.0-win-x64.exe`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.3.0/IPRO-Workbench-0.3.0-win-x64.exe) | 161 MB |

2. **核對檔案**，確認沒有下載壞掉：

    === "macOS"

        在「終端機」的下載資料夾執行：

        ```bash
        shasum -a 256 IPRO-Workbench-0.3.0-mac-arm64.dmg
        ```

        **應該看到**：`95c76b8e3e677299f42d7e167b6cffdb08a6093707883150e81e268887c53c5d`

    === "Windows"

        在 PowerShell 的下載資料夾執行：

        ```powershell
        (Get-FileHash .\IPRO-Workbench-0.3.0-win-x64.exe -Algorithm SHA256).Hash
        ```

        **應該看到**：`F4F9FFEF22DD4DDB874E70E7BB407680751AD6677F395CE6C39179401E145BC5`

    值不同就重新下載。

3. **安裝並開啟**

    === "macOS"

        打開 dmg，把 **IPRO Workbench** 拖進「應用程式」，再從「應用程式」開啟。第一次開啟時 macOS 說無法驗證開發者：到「系統設定 → 隱私權與安全性」，往下找到 IPRO Workbench，按 **仍要打開**，再開一次。

    === "Windows"

        按兩下安裝檔。出現「Windows 已保護您的電腦」時，按 **其他資訊**，確認名稱是 IPRO-Workbench 後按 **仍要執行**。安裝對象選「只為目前的使用者」，按 **安裝**、**完成**，再從開始功能表開啟。

    **應該看到**：IPRO Workbench 視窗，中間是「IPRO 首頁」，左邊的 IPRO 側邊欄有「應用程式」「開發板」「開發環境」三區。

</div>

## 2. 補齊開發環境 { #environment }

<div class="ipro-steps" markdown>

1. **（只有 macOS）先裝 Apple 的命令列工具與兩個建置工具。** 在「終端機」執行，已經裝過的會自動略過：

    ```bash
    xcode-select --install
    brew install cmake ninja
    ```

    沒有 `brew` 指令時，先依 <https://brew.sh> 的一行指令安裝 Homebrew。

2. **按首頁橫幅的「補齊環境」。** IPRO Workbench 從 GitHub 下載並安裝工具鏈、IntelProCube 等缺少的項目（Windows 也包括 CMake、Ninja 與 Python）。

    **應該看到**：下方「輸出」面板切到 **IPRO Setup**，一項一項顯示下載與安裝；一般網路約兩分鐘。完成後側邊欄「開發環境」每一列都是綠色勾勾。

3. **裝 kconfiglib。**「Python（menuconfig）」那一列說缺 kconfiglib 時，在終端機執行，再按「開發環境」上方的重新檢查：

    === "macOS"

        ```bash
        python3 -m pip install kconfiglib
        ```

    === "Windows"

        ```powershell
        python -m pip install kconfiglib windows-curses
        ```

</div>

還有紅色項目時，把滑鼠移到那一列看說明；常見的幾種見[安裝 IPRO Workbench：疑難排解](../workbench/install.md#troubleshooting)。

## 3. 從 GitHub 裝 SDK V2.4.1 { #sdk }

<div class="ipro-steps" markdown>

1. **在首頁按「從 GitHub 安裝 SDK…」**，在清單中選 **IPRO-SDK-V2.4.1**（說明欄寫「最新版」）。

    **應該看到**：下方「輸出」的 **IPRO Setup** 顯示下載與解壓，完成後跳出通知「已將 IPRO-SDK-V2.4.1 安裝到 …」，SDK 在家目錄的 `IPRO/SDK/IPRO-SDK-V2.4.1`。

2. **按通知上的「開啟 SDK」。**

    **應該看到**：側邊欄「應用程式」依分類列出 SDK 裡的應用程式。

3. **已經自己下載過 SDK 時**，不必再裝：在首頁按 **開啟 SDK…**，選解壓出來的 `IPRO-SDK-V2.4.1` 資料夾。

</div>

## 4. 接上 Reef { #connect }

<div class="ipro-steps" markdown>

1. **撥開關**：SW7 撥到 **CAM**（相機才有電），SW8 撥到 **PWR**。開關位置見 [IPRO7AI Reef EVK：開關與跳線](../hardware/boards/reef-evk.md#jumpers)。

2. **用排線把探棒的 CN_UART 接到 Reef 的 U6**（板子先不要上電）。

    !!! warning "排線方向"
        一定要用兩端腳序對調的排線。腳序相同的排線會把 UART 與控制線接錯，探棒的 3.3 V 也會接到 U6 的 RESET。接法見 [IPRO7AI Reef EVK：除錯排座 U6](../hardware/boards/reef-evk.md#debug-connector)。

3. **接上兩條 USB 線**：探棒接電腦，Reef 的 USB-C 接電腦或 USB 充電器。

    **應該看到**：Reef 的綠色電源燈 LED2 亮起；側邊欄「開發板」出現「IPRO 除錯探棒」與兩個連接埠，例如 macOS 的 `UART cu.usbmodemXXXX · CCI cu.usbmodemYYYY`、Windows 的 `UART COM5 · CCI COM6`。工具列顯示琥珀色的「無探棒」時，換一條 USB 線，盡量直接接電腦、不經過集線器。

</div>

## 5. 燒錄開箱韌體 { #reef-demo }

<div class="ipro-steps" markdown>

1. **選應用程式**：在側邊欄「應用程式」的搜尋框輸入 `reef_demo`，點 **ipro7ai_reef_demo**。

    **應該看到**：工具列與狀態列都顯示 `ipro7ai_reef_demo`。

2. **按首頁的「建置、燒錄並監看」**（macOS `Cmd+Alt+R`，Windows `Ctrl+Alt+R`）。探棒會自己讓 Reef 進入下載模式，不必按板上的按鍵。

    **應該看到**，依序是：

    1. 「輸出」的 **IPRO Build** 顯示編譯過程，最後列出記憶體用量。以 V2.4.1 建置時是：

        ```text
                   flash:      250192 B         1 MB     23.86%
                   psram:       45376 B         8 MB      0.54%
                   ocram:       32144 B       256 KB     12.26%
                  hbnram:        2460 B         4 KB     60.06%
        ```

    2. **IPRO Flash** 顯示燒錄進度，最後一行是 `[All Success]`。
    3. 下方開出 **IPRO Monitor**，Reef 重新開機，RGB LED 以藍光呼吸一次後熄滅，畫面出現開機訊息（節錄）：

        ```text
        I (…) REEF:   IPRO7AI Reef carrier demo
        I (…) REEF:   UART0 TX=20 RX=21  RGB=G24  SPK_EN=G25(hi)
        ...
        I (…) REEF: shell ready - `reef`, `led`, `btn`, `spk`, `mic`, `sd`, `fin`, `cam`, `hp`
        ```

</div>

任何一步失敗，IDE 會停在那一步，並跳出說明與「重試」「選擇連接埠」等按鈕。

## 6. 自我檢查 { #selftest }

<div class="ipro-steps" markdown>

1. **在 IPRO Monitor 按一下 Enter。**

    **應該看到**：提示字元 `ipro />`。

2. **輸入 `reef selftest` 再按 Enter。** 約 3 秒內 LED 依序亮紅、綠、藍，喇叭發出 1 kHz 短音。

    **應該看到**（接 OV5640、未插 SD 卡時）：

    ```text
    ipro />reef selftest
    [1/4] RGB LED: red, green, blue
    [2/4] speaker: 1 kHz, 300 ms, 20%
    [3/4] SD slot: empty, supply on
    [4/4] camera bus: __rti_name_ov5640 at 0x3C
    done - keys: press any and run `btn status`
    ```

    沒接相機時第 4 行是 `no sensor`，插了 SD 卡時第 3 行是 `something seated`，這些都正常。

3. **按按鍵**：依序按 SW3、SW4、SW5 與 SW1（BOOT），RGB LED 分別亮紅、綠、藍、白光。

</div>

到這裡，電腦、探棒與板子都確定沒問題了。開箱韌體的其他指令（`led`、`mic`、`cam`、`sd`…）見[第一個 FreeRTOS 應用：開箱韌體的指令](first-app-freertos.md#commands)。

## 7. 建立自己的應用程式 { #own-app }

<div class="ipro-steps" markdown>

1. **新增應用程式**：在「應用程式」清單上方按 **＋**（新增應用程式…）。「從何開始」選 **開發板的 Hello World**，開發板選 **IPRO7AI Reef**，名稱輸入 `my_app`，分類保留 `user`，按 **建立**。

    名稱只能用小寫英文字母、數字與底線，並以字母開頭。

    **應該看到**：清單多了 `user/my_app`，它成為目前的應用程式，編輯器打開它的 `main.c`。

2. **執行一次**：按 **建置、燒錄並監看**。

    **應該看到**：IPRO Monitor 出現 `I (…) APP: Hello from my_app`。

3. **改一行程式**：在 `main.c` 找到 `cmd_hello` 函式，把它印的文字改成你自己的：

    ```c title="apps/user/my_app/main.c"
    static int cmd_hello(int argc, char **argv)
    {
        (void)argc;
        (void)argv;
        IPRO_LOGI(TAG, "Hello, Reef!");   /* 原本是 "Hello from my_app" */
        return 0;
    }
    ```

    存檔（`Cmd+S`／`Ctrl+S`），再按一次 **建置、燒錄並監看**。

4. **確認改動已經在板子上**：Reef 開機後，在 IPRO Monitor 輸入 `hello`。

    **應該看到**：

    ```text
    ipro />hello
    I (…) APP: Hello, Reef!
    ```

</div>

完成。`my_app` 放在 SDK 的 `apps/user/my_app`，之後的開發都從這裡開始：加功能、用 **設定（Kconfig）…** 開關元件、用 **腳位設定…** 指定 GPIO，見[開發應用程式](../workbench/develop.md)。

## 命令列版（不用 Workbench） { #command-line }

macOS（Apple 晶片，macOS 26 以上）與 Linux（x86-64）可以全部在終端機完成。指令都在同一個資料夾（例如家目錄）執行；接線與自我檢查同上面的[第 4 步](#connect)與[第 6 步](#selftest)。

<div class="ipro-steps" markdown>

1. **裝建置工具**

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

2. **下載 SDK、工具鏈與 IntelProCube，並核對**

    === "macOS"

        ```bash
        curl -LO https://github.com/INTELPRO-INC/IPRO-SDK/releases/download/IPRO-SDK-V2.4.1/IPRO-SDK-V2.4.1.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-toolchain/releases/download/v14.2.1-20240816/IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-cube/releases/download/v0.7.0.1/IntelProCube-0.7.0.1-macos-arm64.tar.gz
        shasum -a 256 IPRO-SDK-V2.4.1.tar.gz IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz IntelProCube-0.7.0.1-macos-arm64.tar.gz
        ```

        **應該看到**：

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

        **應該看到**：

        ```text
        c491e0c80599eaaf2d256a2d20a397ced11410472e5fc2f2eb08b7fc0c027df9  IPRO-SDK-V2.4.1.tar.gz
        358484fd764a4398c16c0096a93a04d16145c31aba7d8607592ea123b54caaf9  IPRO-toolchain-linux-x64-14.2.1-20240816.tar.gz
        efc5765ca402d0af00b42489dd61a74481531875b871517af5c0bca9d7387df9  IntelProCube-0.7.0.1-linux-x64.tar.gz
        ```

    任何一個值不同就重新下載那個檔案。工具鏈較大：macOS 版 375 MB，Linux 版 1.3 GB。

3. **解壓**：工具鏈放 `/opt/toolchain`（SDK 預設從 `/opt/toolchain/riscv_ipro7/` 找編譯器，`sudo` 會問你的登入密碼），IntelProCube 放 `~/ipro`。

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

    **應該看到**：最後一行以 `riscv64-unknown-elf-gcc` 開頭、版本是 14.2.1。用瀏覽器下載的 macOS 檔案，解壓前先執行 `xattr -d com.apple.quarantine <檔名>`，否則 macOS 會擋下裡面的程式。

4. **建置開箱韌體**

    ```bash
    cd IPRO-SDK-V2.4.1
    ./build_freertos.sh ipro7ai_reef_demo
    ```

    **應該看到**（時間與路徑依電腦而不同）：

    ```text
    Project: ipro7ai_reef_demo  (platform/ipro7ai_reef_demo)

    → Building ipro7ai_reef_demo...
    ✓ Build succeeded (9s)
      Binary: <SDK>/apps/platform/ipro7ai_reef_demo/build/build_out/ipro7ai_reef_demo_IPRO7.bin (244 KB)
    ```

5. **找出探棒的主控台序列埠**：接好探棒與 Reef（[第 4 步](#connect)）後執行：

    === "macOS"

        ```bash
        ls /dev/cu.usbmodem*
        ```

        **應該看到**兩個名稱，結尾是 `02` 的那個是主控台，以下寫作 `/dev/cu.usbmodemXXXX`。

    === "Linux"

        ```bash
        ls /dev/ttyACM*
        ```

        **應該看到**兩個名稱，編號較小的通常是主控台（沒有其他 USB 序列裝置時是 `/dev/ttyACM0`）；下一步燒錄停在握手階段時，改用另一個。開啟序列埠出現 `Permission denied` 時，執行 `sudo usermod -aG dialout $USER` 後重新登入。

6. **燒錄**：在 IntelProCube 資料夾執行。IntelProCube 0.7.0.1 會經探棒自己讓 Reef 進入下載模式。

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

    SDK 若不是解壓在家目錄，把 `~/IPRO-SDK-V2.4.1` 換成它的位置。

    **應該看到**：最後一行是 `[All Success]`。工具即使燒錄失敗也會以 0 結束，只能看這一行判斷。

7. **開主控台並自我檢查**：以 115200 baud 開啟同一個序列埠，按一下 Reef 的 SW2（RESET），開機訊息出現後輸入 `reef selftest`，結果同[第 6 步](#selftest)。

    === "macOS"

        ```bash
        screen /dev/cu.usbmodemXXXX 115200
        ```

        結束：按 ++ctrl+a++，再按 ++k++，回答 `y`。

    === "Linux"

        ```bash
        picocom -b 115200 /dev/ttyACM0
        ```

        結束：按 ++ctrl+a++，再按 ++ctrl+x++。沒有 `picocom` 時以 `sudo apt install picocom` 安裝。

</div>

在命令列建立自己的應用程式，見[建立第一個自己的應用](../tutorials/first-own-app.md)。Windows 不用 Workbench 時，改用 Online Setup，見 [Windows 安裝與 VS Code](windows.md)。

## 卡關速查 { #troubleshooting }

| 現象 | 原因 | 處理 |
|---|---|---|
| macOS 說無法驗證開發者 | 安裝檔沒有 Apple 的簽章 | 「系統設定 → 隱私權與安全性」按 **仍要打開** |
| Windows 顯示「Windows 已保護您的電腦」 | 安裝檔沒有 Microsoft 的簽章 | 按 **其他資訊** → **仍要執行** |
| 「開發環境」的 CMake 或建置程式是紅色（macOS） | macOS 的建置工具不由 IDE 安裝 | 執行 `xcode-select --install` 與 `brew install cmake ninja`，再按重新檢查 |
| 「Python（menuconfig）」是紅色 | 沒有 kconfiglib | 依[第 2 步](#environment)安裝，再按重新檢查 |
| 工具列顯示琥珀色的「無探棒」 | 電腦找不到 IPRO 除錯探棒 | 換一條能傳資料的 USB 線，直接接電腦 |
| 綠色電源燈 LED2 不亮 | Reef 沒有供電 | Reef 只能由 USB-C 供電，換線或換電源 |
| 燒錄停在握手階段，沒有 `[All Success]` | 板子沒有進入下載模式，或序列埠被別的程式占用 | 關掉其他開著序列埠的程式；手動進入下載模式：按住 SW1（BOOT），按一下 SW2（RESET），放開 SW1，再燒一次 |
| 燒錄成功但監看視窗沒有字 | 板子還在下載模式，或排線方向錯 | 按一下 SW2；確認排線兩端腳序對調 |
| 畫面是亂碼 | 鮑率不是 115200 | 以 115200、8N1 重新開啟 |
| `[4/4] camera bus: no sensor` | 沒接相機、排線沒插好，或 SW7 不在 CAM | 拔掉 USB-C 後重插相機排線；SW7 撥到 CAM |
| 輸入 `hello` 仍印出 `Hello from my_app` | 板子跑的還是改之前的韌體 | 確認 `main.c` 已存檔，再按一次 **建置、燒錄並監看** |

更多狀況見 [IPRO Workbench 疑難排解](../workbench/troubleshooting.md)與[燒錄與序列埠](flash-and-monitor.md#troubleshooting)。

## 下一步 { #next-steps }

- [建置與燒錄流程](../tutorials/build-and-flash.md)：改程式、建置、燒錄、看主控台的日常迴圈。
- [測試你的應用](../tutorials/testing.md)：在主機與板子上測試自己的應用。
- [第一個 BLE 應用](../tutorials/first-ble-app.md)：讓 Reef 廣播並讓手機連上。
- [IPRO AI Teach](../teach/index.md)：不寫程式，教 Reef 辨識影像、聲紋與感測訊號。
- [IPRO7AI Reef EVK](../hardware/boards/reef-evk.md)：板子的開關、腳位與擴充排針。
