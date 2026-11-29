---
title: "Start from Zero"
description: A new computer and an IPRO7AI Reef EVK V4.0, one page to follow — install IPRO Workbench, set up SDK V2.4.1, flash the out-of-box firmware and pass the self-test, then create, change and run your own first application.
---

# Start from Zero

This page boils the essential steps of the Get Started and IPRO Workbench chapters down to one path: from a computer with nothing installed to a Reef running the out-of-box firmware, with your own application printing a message on the board. It takes about 30 minutes, not counting downloads.

Each step says **what to do**, **where to click or what to type**, and what you **should see** when it worked. If you do not see it, read the notes of that step first, then the [quick fixes](#troubleshooting) at the end of the page.

!!! abstract "When you finish this page, you have"
    - IPRO Workbench 0.3.0, plus the RISC-V toolchain and the IntelProCube flash tool that it installs for you
    - IPRO SDK V2.4.1
    - A Reef that runs the out-of-box firmware `ipro7ai_reef_demo` and passes `reef selftest`
    - Your own application `my_app`, with one line of code changed, running on the Reef

## 0. Prepare { #prepare }

| What you need | Details |
|---|---|
| IPRO7AI Reef EVK V4.0 | Silkscreen "IPRO7AI REEF EVK V4.0"; get it from INTELPRO |
| IPRO Debug Probe and its cable | The probe connects to the Reef's console and flashing pins, and puts the board into download mode by itself. The cable is pin-reversed (probe pin n to U6 pin 7 − n). Ask INTELPRO for one |
| Two USB cables | One USB-C cable to power the Reef, one to connect the probe to the computer. Both must carry data; charge-only cables do not work |
| Computer | A Mac with Apple silicon (the toolchain needs macOS 26 or later), or Windows 11 (x64). It needs access to GitHub and about 4 GB of disk space |
| Optional | OV5640 FLEX-24 camera module, microSD card, 8 Ω speaker (on J_SPK). The self-test uses them; you can finish this page without them |

On Linux or an Intel Mac, or if you want to do everything in a terminal, use the [command-line version](#command-line) instead.

## 1. Install IPRO Workbench { #install }

<div class="ipro-steps" markdown>

1. **Download the installer** from the IPRO Workbench 0.3.0 release page <https://github.com/INTELPRO-INC/ipro-workbench/releases/tag/v0.3.0>:

    | System | Installer | Size |
    |---|---|---|
    | macOS (Apple silicon) | [`IPRO-Workbench-0.3.0-mac-arm64.dmg`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.3.0/IPRO-Workbench-0.3.0-mac-arm64.dmg) | 201 MB |
    | Windows 11 (x64) | [`IPRO-Workbench-0.3.0-win-x64.exe`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.3.0/IPRO-Workbench-0.3.0-win-x64.exe) | 161 MB |

2. **Verify the file** to make sure the download is not damaged:

    === "macOS"

        In Terminal, in your Downloads folder, run:

        ```bash
        shasum -a 256 IPRO-Workbench-0.3.0-mac-arm64.dmg
        ```

        **You should see**: `95c76b8e3e677299f42d7e167b6cffdb08a6093707883150e81e268887c53c5d`

    === "Windows"

        In PowerShell, in your Downloads folder, run:

        ```powershell
        (Get-FileHash .\IPRO-Workbench-0.3.0-win-x64.exe -Algorithm SHA256).Hash
        ```

        **You should see**: `F4F9FFEF22DD4DDB874E70E7BB407680751AD6677F395CE6C39179401E145BC5`

    If the value differs, download the file again.

3. **Install and open it**

    === "macOS"

        Open the dmg, drag **IPRO Workbench** into Applications, and open it from Applications. If macOS says it cannot verify the developer the first time, go to System Settings → Privacy & Security, scroll down to IPRO Workbench, click **Open Anyway**, and open it again.

    === "Windows"

        Double-click the installer. If "Windows protected your PC" appears, click **More info**, check that the name is IPRO-Workbench, and click **Run anyway**. Choose to install for the current user only, click **Install** and then **Finish**, and open it from the Start menu.

    **You should see**: the IPRO Workbench window, with IPRO Home in the middle and the IPRO side bar on the left with its three sections, **Applications**, **Board** and **Environment**.

</div>

## 2. Complete the development environment { #environment }

<div class="ipro-steps" markdown>

1. **(macOS only) Install Apple's command-line tools and two build tools first.** Run in Terminal; anything already installed is skipped:

    ```bash
    xcode-select --install
    brew install cmake ninja
    ```

    If there is no `brew` command, install Homebrew first with the one-line command on <https://brew.sh>.

2. **Click Fix Environment in the IPRO Home banner.** IPRO Workbench downloads the toolchain, IntelProCube and any other missing item from GitHub and installs them (on Windows, also CMake, Ninja and Python).

    **You should see**: the **Output** panel at the bottom switches to **IPRO Setup** and shows each item being downloaded and installed; on a typical network this takes about two minutes. When it is done, every row under **Environment** in the side bar has a green check mark.

3. **Install kconfiglib.** If the **Python (menuconfig)** row says kconfiglib is missing, run this in a terminal, then click **Check Again** at the top of **Environment**:

    === "macOS"

        ```bash
        python3 -m pip install kconfiglib
        ```

    === "Windows"

        ```powershell
        python -m pip install kconfiglib windows-curses
        ```

</div>

If a row is still red, hover over it to read why; the common cases are in [Install IPRO Workbench: Troubleshooting](../workbench/install.md#troubleshooting).

## 3. Install SDK V2.4.1 from GitHub { #sdk }

<div class="ipro-steps" markdown>

1. **On IPRO Home, click Install SDK from GitHub…** and pick **IPRO-SDK-V2.4.1** in the list (its description says "latest").

    **You should see**: **IPRO Setup** in **Output** shows the download and the extraction, then the notification "Installed IPRO-SDK-V2.4.1 in …." appears. The SDK is in `IPRO/SDK/IPRO-SDK-V2.4.1` in your home folder.

2. **Click Open SDK on the notification.**

    **You should see**: **Applications** in the side bar lists the SDK's applications by category.

3. **Already downloaded the SDK yourself?** You do not need to install it again: on IPRO Home, click **Open SDK…** and choose the `IPRO-SDK-V2.4.1` folder you unpacked.

</div>

## 4. Connect the Reef { #connect }

<div class="ipro-steps" markdown>

1. **Set the switches**: SW7 to **CAM** (so the camera has power) and SW8 to **PWR**. Where they are: [IPRO7AI Reef EVK: Switches and jumpers](../hardware/boards/reef-evk.md#jumpers).

2. **Connect the probe's CN_UART to the Reef's U6 with the cable** (board still unpowered).

    !!! warning "Cable direction"
        Always use the pin-reversed cable. A straight cable puts the UART and control lines on the wrong pins, and the probe's 3.3 V lands on U6 RESET. Wiring: [IPRO7AI Reef EVK: Debug connector U6](../hardware/boards/reef-evk.md#debug-connector).

3. **Plug in both USB cables**: the probe into the computer, and the Reef's USB-C into the computer or a USB charger.

    **You should see**: the Reef's green power LED, LED2, lights; **IPRO Debug Probe** and its two ports appear under **Board** in the side bar, for example `UART cu.usbmodemXXXX · CCI cu.usbmodemYYYY` on macOS or `UART COM5 · CCI COM6` on Windows. If the toolbar shows "no probe" in amber, try another USB cable, and connect it directly to the computer rather than through a hub whenever possible.

</div>

## 5. Flash the out-of-box firmware { #reef-demo }

<div class="ipro-steps" markdown>

1. **Select the application**: type `reef_demo` in the search box of **Applications** in the side bar, and click **ipro7ai_reef_demo**.

    **You should see**: both the toolbar and the status bar show `ipro7ai_reef_demo`.

2. **Click Build, Flash and Monitor on IPRO Home** (`Cmd+Alt+R` on macOS, `Ctrl+Alt+R` on Windows). The probe puts the Reef into download mode by itself; you do not need to press the board's keys.

    **You should see**, in this order:

    1. **IPRO Build** in **Output** shows the compilation and, at the end, the memory usage. Built from V2.4.1 it is:

        ```text
                   flash:      250192 B         1 MB     23.86%
                   psram:       45376 B         8 MB      0.54%
                   ocram:       32144 B       256 KB     12.26%
                  hbnram:        2460 B         4 KB     60.06%
        ```

    2. **IPRO Flash** shows the flashing progress; the last line is `[All Success]`.
    3. **IPRO Monitor** opens below, the Reef restarts, the RGB LED breathes blue once and goes out, and the boot messages appear (excerpt):

        ```text
        I (…) REEF:   IPRO7AI Reef carrier demo
        I (…) REEF:   UART0 TX=20 RX=21  RGB=G24  SPK_EN=G25(hi)
        ...
        I (…) REEF: shell ready - `reef`, `led`, `btn`, `spk`, `mic`, `sd`, `fin`, `cam`, `hp`
        ```

</div>

If any step fails, the IDE stops at that step and shows an explanation with buttons such as **Retry** and **Select Port**.

## 6. Run the self-test { #selftest }

<div class="ipro-steps" markdown>

1. **Press Enter once in IPRO Monitor.**

    **You should see**: the prompt `ipro />`.

2. **Type `reef selftest` and press Enter.** Within about 3 seconds the LED lights red, green and blue in turn, and the speaker plays a short 1 kHz tone.

    **You should see** (with the OV5640 connected and no SD card):

    ```text
    ipro />reef selftest
    [1/4] RGB LED: red, green, blue
    [2/4] speaker: 1 kHz, 300 ms, 20%
    [3/4] SD slot: empty, supply on
    [4/4] camera bus: __rti_name_ov5640 at 0x3C
    done - keys: press any and run `btn status`
    ```

    Without a camera, line 4 reads `no sensor`; with an SD card, line 3 reads `something seated`. Both are normal.

3. **Press the keys**: press SW3, SW4, SW5 and SW1 (BOOT) in turn; the RGB LED lights red, green, blue and white.

</div>

The computer, the probe and the board are now known to work. For the out-of-box firmware's other commands (`led`, `mic`, `cam`, `sd`…), see [First FreeRTOS Application: Commands of the out-of-box firmware](first-app-freertos.md#commands).

## 7. Create your own application { #own-app }

<div class="ipro-steps" markdown>

1. **Start a new application**: click **+** (**New Application…**) above the **Applications** list. Under **Start from**, choose **Hello World for a board**; under **Board**, choose **IPRO7AI Reef**; enter `my_app` as the name, leave the category as `user`, and click **Create**.

    The name can only contain lowercase letters, digits and underscores, and must start with a letter.

    **You should see**: `user/my_app` appears in the list and becomes the current application, and the editor opens its `main.c`.

2. **Run it once**: click **Build, Flash and Monitor**.

    **You should see**: `I (…) APP: Hello from my_app` in IPRO Monitor.

3. **Change one line of code**: in `main.c`, find the function `cmd_hello` and change the text it prints to your own:

    ```c title="apps/user/my_app/main.c"
    static int cmd_hello(int argc, char **argv)
    {
        (void)argc;
        (void)argv;
        IPRO_LOGI(TAG, "Hello, Reef!");   /* was "Hello from my_app" */
        return 0;
    }
    ```

    Save the file (`Cmd+S` / `Ctrl+S`) and click **Build, Flash and Monitor** again.

4. **Check that the change is on the board**: after the Reef boots, type `hello` in IPRO Monitor.

    **You should see**:

    ```text
    ipro />hello
    I (…) APP: Hello, Reef!
    ```

</div>

Done. `my_app` lives in the SDK's `apps/user/my_app`, and your development starts from here: add features, turn components on and off with **Settings (Kconfig)…**, and assign GPIOs with **Pin Configuration…**; see [Develop an Application](../workbench/develop.md).

## Command-line version (without Workbench) { #command-line }

On macOS (Apple silicon, macOS 26 or later) and Linux (x86-64) you can do everything in a terminal. Run all the commands in the same folder (your home folder, for example); the wiring and the self-test are the same as [step 4](#connect) and [step 6](#selftest) above.

<div class="ipro-steps" markdown>

1. **Install the build tools**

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

2. **Download the SDK, the toolchain and IntelProCube, and verify them**

    === "macOS"

        ```bash
        curl -LO https://github.com/INTELPRO-INC/IPRO-SDK/releases/download/IPRO-SDK-V2.4.1/IPRO-SDK-V2.4.1.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-toolchain/releases/download/v14.2.1-20240816/IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-cube/releases/download/v0.7.0.1/IntelProCube-0.7.0.1-macos-arm64.tar.gz
        shasum -a 256 IPRO-SDK-V2.4.1.tar.gz IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz IntelProCube-0.7.0.1-macos-arm64.tar.gz
        ```

        **You should see**:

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

        **You should see**:

        ```text
        c491e0c80599eaaf2d256a2d20a397ced11410472e5fc2f2eb08b7fc0c027df9  IPRO-SDK-V2.4.1.tar.gz
        358484fd764a4398c16c0096a93a04d16145c31aba7d8607592ea123b54caaf9  IPRO-toolchain-linux-x64-14.2.1-20240816.tar.gz
        efc5765ca402d0af00b42489dd61a74481531875b871517af5c0bca9d7387df9  IntelProCube-0.7.0.1-linux-x64.tar.gz
        ```

    If any value differs, download that file again. The toolchain is the large one: 375 MB for macOS, 1.3 GB for Linux.

3. **Unpack**: the toolchain goes into `/opt/toolchain` (the SDK looks for the compiler in `/opt/toolchain/riscv_ipro7/` by default; `sudo` asks for your login password), and IntelProCube into `~/ipro`.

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

    **You should see**: the last line starts with `riscv64-unknown-elf-gcc` and shows version 14.2.1. If you downloaded the macOS files with a browser, run `xattr -d com.apple.quarantine <file>` before unpacking, or macOS stops the programs inside.

4. **Build the out-of-box firmware**

    ```bash
    cd IPRO-SDK-V2.4.1
    ./build_freertos.sh ipro7ai_reef_demo
    ```

    **You should see** (the time and paths depend on your computer):

    ```text
    Project: ipro7ai_reef_demo  (platform/ipro7ai_reef_demo)

    → Building ipro7ai_reef_demo...
    ✓ Build succeeded (9s)
      Binary: <SDK>/apps/platform/ipro7ai_reef_demo/build/build_out/ipro7ai_reef_demo_IPRO7.bin (244 KB)
    ```

5. **Find the probe's console port**: with the probe and the Reef connected ([step 4](#connect)), run:

    === "macOS"

        ```bash
        ls /dev/cu.usbmodem*
        ```

        **You should see** two names. The one ending in `02` is the console, written `/dev/cu.usbmodemXXXX` below.

    === "Linux"

        ```bash
        ls /dev/ttyACM*
        ```

        **You should see** two names. The lower number is usually the console (`/dev/ttyACM0` when there is no other USB serial device); if flashing in the next step stops at the handshake, use the other one. If opening the port gives `Permission denied`, run `sudo usermod -aG dialout $USER` and log in again.

6. **Flash**: run this from the IntelProCube folder. IntelProCube 0.7.0.1 puts the Reef into download mode by itself through the probe.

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

    If you did not unpack the SDK in your home folder, replace `~/IPRO-SDK-V2.4.1` with its location.

    **You should see**: the last line is `[All Success]`. The tool exits with 0 even when flashing fails, so only this line tells you it worked.

7. **Open the console and run the self-test**: open the same serial port at 115200 baud, press SW2 (RESET) on the Reef once, and when the boot messages appear, type `reef selftest`. The result is the same as in [step 6](#selftest).

    === "macOS"

        ```bash
        screen /dev/cu.usbmodemXXXX 115200
        ```

        To quit: press ++ctrl+a++, then ++k++, and answer `y`.

    === "Linux"

        ```bash
        picocom -b 115200 /dev/ttyACM0
        ```

        To quit: press ++ctrl+a++, then ++ctrl+x++. If there is no `picocom`, install it with `sudo apt install picocom`.

</div>

To create your own application on the command line, see [Create Your First Application](../tutorials/first-own-app.md). On Windows without Workbench, use Online Setup instead; see [Windows Setup & VS Code](windows.md).

## Quick fixes { #troubleshooting }

| Symptom | Cause | Fix |
|---|---|---|
| macOS says it cannot verify the developer | The installer has no Apple signature | In System Settings → Privacy & Security, click **Open Anyway** |
| Windows shows "Windows protected your PC" | The installer has no Microsoft signature | Click **More info** → **Run anyway** |
| CMake or the build program is red under **Environment** (macOS) | On macOS the IDE does not install the build tools | Run `xcode-select --install` and `brew install cmake ninja`, then click **Check Again** |
| **Python (menuconfig)** is red | kconfiglib is missing | Install it as in [step 2](#environment), then click **Check Again** |
| The toolbar shows "no probe" in amber | The computer cannot find the IPRO Debug Probe | Try another USB cable that carries data, and connect it directly to the computer |
| The green power LED, LED2, stays off | The Reef has no power | The Reef is powered only through USB-C; try another cable or power source |
| Flashing stops at the handshake without `[All Success]` | The board did not enter download mode, or another program holds the serial port | Close other programs that have the serial port open; enter download mode by hand: hold SW1 (BOOT), press SW2 (RESET) once, release SW1, and flash again |
| Flashing succeeded but the monitor shows nothing | The board is still in download mode, or the cable is the wrong way round | Press SW2 once; check that the cable is pin-reversed |
| Garbage characters | The baud rate is not 115200 | Open the port again at 115200, 8N1 |
| `[4/4] camera bus: no sensor` | No camera, the camera cable is not seated, or SW7 is not on CAM | Unplug USB-C and reseat the camera cable; set SW7 to CAM |
| `hello` still prints `Hello from my_app` | The board still runs the firmware from before the change | Check that `main.c` is saved, then click **Build, Flash and Monitor** again |

For more cases, see [IPRO Workbench Troubleshooting](../workbench/troubleshooting.md) and [Flashing & Serial Console](flash-and-monitor.md#troubleshooting).

## Next steps { #next-steps }

- [Build and Flash Workflow](../tutorials/build-and-flash.md): the everyday loop of changing code, building, flashing and reading the console.
- [Test Your Application](../tutorials/testing.md): test your own application on the host and on the board.
- [Your First BLE Application](../tutorials/first-ble-app.md): make the Reef advertise and connect a phone to it.
- [IPRO AI Teach](../teach/index.md): teach the Reef images, voices and sensor signals without writing code.
- [IPRO7AI Reef EVK](../hardware/boards/reef-evk.md): the board's switches, pins and expansion headers.
