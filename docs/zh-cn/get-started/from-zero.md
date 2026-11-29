---
title: "从 0 开始（懒人包）"
description: 一台新电脑加一块 IPRO7AI Reef EVK V4.0，照着这一页做：安装 IPRO Workbench、装好 SDK V2.4.1、烧录出厂固件并通过自检，再创建、修改并运行自己的第一个应用程序。
---

# 从 0 开始（懒人包）

这一页把“开始使用”与“IPRO Workbench”两章的必要步骤浓缩成一条路线：从一台什么都还没安装的电脑，到 Reef 运行出厂固件、你自己的应用程序也在开发板上打印出信息。下载时间另计，约 30 分钟。

每一步都写明了**要做什么**、**点击哪里或输入什么命令**，以及做对时**应看到**什么。没看到时，先看那一步的说明，再看页尾的[故障速查](#troubleshooting)。

!!! abstract "完成本页后，你将拥有"
    - IPRO Workbench 0.3.0，以及它为你安装好的 RISC-V 工具链与烧录工具 IntelProCube
    - IPRO SDK V2.4.1
    - 一块运行出厂固件 `ipro7ai_reef_demo`、通过 `reef selftest` 的 Reef
    - 你自己的应用程序 `my_app`：改过一行代码，在 Reef 上运行

## 0. 准备 { #prepare }

| 要准备 | 说明 |
|---|---|
| IPRO7AI Reef EVK V4.0 | 丝印“IPRO7AI REEF EVK V4.0”，向 INTELPRO 获取 |
| IPRO Debug Probe 与排线 | 探针连接 Reef 的控制台与烧录引脚，并且能自动让开发板进入下载模式。排线两端的引脚顺序要对调（探针第 n 脚接 U6 第 7 − n 脚）。向 INTELPRO 索取 |
| 两根 USB 线 | 一根 USB-C 为 Reef 供电，一根把探针连接到电脑。两根都要支持数据传输，不能是只能充电的线 |
| 电脑 | Apple 芯片的 Mac（工具链需要 macOS 26 及以上版本），或 Windows 11（x64）。要能访问 GitHub，约需 4 GB 磁盘空间 |
| 可选 | OV5640 FLEX-24 摄像头模组、microSD 卡、8 Ω 扬声器（接 J_SPK）。自检会用到；没有也能完成本页 |

使用 Linux、Intel 芯片的 Mac，或想全部在终端中完成时，请改看[命令行版](#command-line)。

## 1. 安装 IPRO Workbench { #install }

<div class="ipro-steps" markdown>

1. **下载安装程序**，从 IPRO Workbench 0.3.0 的发布页 <https://github.com/INTELPRO-INC/ipro-workbench/releases/tag/v0.3.0>：

    | 系统 | 安装程序 | 大小 |
    |---|---|---|
    | macOS（Apple 芯片） | [`IPRO-Workbench-0.3.0-mac-arm64.dmg`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.3.0/IPRO-Workbench-0.3.0-mac-arm64.dmg) | 201 MB |
    | Windows 11（x64） | [`IPRO-Workbench-0.3.0-win-x64.exe`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.3.0/IPRO-Workbench-0.3.0-win-x64.exe) | 161 MB |

2. **校验文件**，确认下载的文件没有损坏：

    === "macOS"

        在“终端”中进入下载文件夹后执行：

        ```bash
        shasum -a 256 IPRO-Workbench-0.3.0-mac-arm64.dmg
        ```

        **应看到**：`95c76b8e3e677299f42d7e167b6cffdb08a6093707883150e81e268887c53c5d`

    === "Windows"

        在 PowerShell 中进入下载文件夹后执行：

        ```powershell
        (Get-FileHash .\IPRO-Workbench-0.3.0-win-x64.exe -Algorithm SHA256).Hash
        ```

        **应看到**：`F4F9FFEF22DD4DDB874E70E7BB407680751AD6677F395CE6C39179401E145BC5`

    值不同时请重新下载。

3. **安装并打开**

    === "macOS"

        打开 dmg，将 **IPRO Workbench** 拖到“应用程序”文件夹，再从“应用程序”中打开。首次打开时，如果 macOS 提示无法验证开发者：前往“系统设置 → 隐私与安全性”，向下找到 IPRO Workbench，点击 **仍要打开**，然后再打开一次。

    === "Windows"

        双击安装程序。出现“Windows 已保护你的电脑”时，点击 **更多信息**，确认名称是 IPRO-Workbench 后点击 **仍要运行**。安装对象选择仅为当前用户安装，点击 **安装**、**完成**，再从“开始”菜单打开。

    **应看到**：IPRO Workbench 窗口，中间是 IPRO Home，左侧的 IPRO 侧边栏有 **Applications**、**Board**、**Environment** 三个区域。

</div>

## 2. 补全开发环境 { #environment }

<div class="ipro-steps" markdown>

1. **（仅限 macOS）先安装 Apple 的命令行工具与两个构建工具。** 在“终端”中执行，已经安装过的会自动跳过：

    ```bash
    xcode-select --install
    brew install cmake ninja
    ```

    没有 `brew` 命令时，先按 <https://brew.sh> 上的一行命令安装 Homebrew。

2. **点击 IPRO Home 横幅上的 Fix Environment。** IPRO Workbench 从 GitHub 下载并安装工具链、IntelProCube 等缺少的项目（Windows 上还包括 CMake、Ninja 与 Python）。

    **应看到**：底部的 **Output** 面板切换到 **IPRO Setup**，逐项显示下载与安装过程；在一般网络环境下大约需要两分钟。完成后，侧边栏 **Environment** 下的每一行都显示绿色对勾。

3. **安装 kconfiglib。** 当 **Python (menuconfig)** 一行提示缺少 kconfiglib 时，在终端中执行以下命令，然后点击 **Environment** 顶部的 **Check Again**：

    === "macOS"

        ```bash
        python3 -m pip install kconfiglib
        ```

    === "Windows"

        ```powershell
        python -m pip install kconfiglib windows-curses
        ```

</div>

仍有红色项目时，将鼠标移到该行上查看说明；常见的几种情况见[安装 IPRO Workbench：故障排除](../workbench/install.md#troubleshooting)。

## 3. 从 GitHub 安装 SDK V2.4.1 { #sdk }

<div class="ipro-steps" markdown>

1. **在 IPRO Home 上点击 Install SDK from GitHub…**，在列表中选择 **IPRO-SDK-V2.4.1**（标注“latest”）。

    **应看到**：底部 **Output** 中的 **IPRO Setup** 显示下载与解压过程，完成后弹出通知“Installed IPRO-SDK-V2.4.1 in ….”，SDK 位于主目录下的 `IPRO/SDK/IPRO-SDK-V2.4.1`。

2. **点击通知上的 Open SDK。**

    **应看到**：侧边栏的 **Applications** 按类别列出 SDK 中的应用程序。

3. **已经自行下载过 SDK 时**，无需再安装：在 IPRO Home 上点击 **Open SDK…**，选择解压出来的 `IPRO-SDK-V2.4.1` 文件夹。

</div>

## 4. 连接 Reef { #connect }

<div class="ipro-steps" markdown>

1. **拨开关**：SW7 拨到 **CAM**（摄像头才有电），SW8 拨到 **PWR**。开关位置见 [IPRO7AI Reef EVK：开关与跳线](../hardware/boards/reef-evk.md#jumpers)。

2. **用排线把探针的 CN_UART 接到 Reef 的 U6**（开发板先不要上电）。

    !!! warning "排线方向"
        一定要用两端引脚顺序对调的排线。引脚顺序相同的排线会把 UART 与控制线接错，探针的 3.3 V 也会接到 U6 的 RESET。接法见 [IPRO7AI Reef EVK：调试插座 U6](../hardware/boards/reef-evk.md#debug-connector)。

3. **接上两根 USB 线**：探针接电脑，Reef 的 USB-C 接电脑或 USB 充电器。

    **应看到**：Reef 的绿色电源指示灯 LED2 亮起；侧边栏 **Board** 下出现 **IPRO Debug Probe** 及其两个端口，例如 macOS 上的 `UART cu.usbmodemXXXX · CCI cu.usbmodemYYYY`、Windows 上的 `UART COM5 · CCI COM6`。工具栏以琥珀色显示“no probe”时，换一根 USB 线，并尽量直接连接到电脑、不经过集线器。

</div>

## 5. 烧录出厂固件 { #reef-demo }

<div class="ipro-steps" markdown>

1. **选择应用程序**：在侧边栏 **Applications** 的搜索框中输入 `reef_demo`，点击 **ipro7ai_reef_demo**。

    **应看到**：工具栏和状态栏都显示 `ipro7ai_reef_demo`。

2. **点击 IPRO Home 上的 Build, Flash and Monitor**（macOS 上为 `Cmd+Alt+R`，Windows 上为 `Ctrl+Alt+R`）。探针会自动让 Reef 进入下载模式，无需按板上的按键。

    **应看到**，依次为：

    1. **Output** 中的 **IPRO Build** 显示编译过程，最后列出内存用量。以 V2.4.1 构建时为：

        ```text
                   flash:      250192 B         1 MB     23.86%
                   psram:       45376 B         8 MB      0.54%
                   ocram:       32144 B       256 KB     12.26%
                  hbnram:        2460 B         4 KB     60.06%
        ```

    2. **IPRO Flash** 显示烧录进度，最后一行为 `[All Success]`。
    3. 下方打开 **IPRO Monitor**，Reef 重新启动，RGB LED 以蓝光呼吸一次后熄灭，屏幕出现启动信息（节选）：

        ```text
        I (…) REEF:   IPRO7AI Reef carrier demo
        I (…) REEF:   UART0 TX=20 RX=21  RGB=G24  SPK_EN=G25(hi)
        ...
        I (…) REEF: shell ready - `reef`, `led`, `btn`, `spk`, `mic`, `sd`, `fin`, `cam`, `hp`
        ```

</div>

任何一步失败时，IDE 都会停在该步骤，并显示说明以及 **Retry**、**Select Port** 等按钮。

## 6. 自检 { #selftest }

<div class="ipro-steps" markdown>

1. **在 IPRO Monitor 中按一下 Enter。**

    **应看到**：提示符 `ipro />`。

2. **输入 `reef selftest` 后按 Enter。** 约 3 秒内 LED 依次亮红、绿、蓝，扬声器发出 1 kHz 短音。

    **应看到**（接了 OV5640、未插 SD 卡时）：

    ```text
    ipro />reef selftest
    [1/4] RGB LED: red, green, blue
    [2/4] speaker: 1 kHz, 300 ms, 20%
    [3/4] SD slot: empty, supply on
    [4/4] camera bus: __rti_name_ov5640 at 0x3C
    done - keys: press any and run `btn status`
    ```

    未接摄像头时第 4 行为 `no sensor`，插了 SD 卡时第 3 行为 `something seated`，这些都正常。

3. **按按键**：依次按 SW3、SW4、SW5 与 SW1（BOOT），RGB LED 分别亮红、绿、蓝、白光。

</div>

到这里，电脑、探针与开发板都已确认没有问题。出厂固件的其他命令（`led`、`mic`、`cam`、`sd`…）见[第一个 FreeRTOS 应用：出厂固件的命令](first-app-freertos.md#commands)。

## 7. 创建自己的应用程序 { #own-app }

<div class="ipro-steps" markdown>

1. **新建应用程序**：点击 **Applications** 列表上方的 **+**（**New Application…**）。在 **Start from** 中选择 **Hello World for a board**，在 **Board** 中选择 **IPRO7AI Reef**，名称输入 `my_app`，类别保留为 `user`，然后点击 **Create**。

    名称只能包含小写字母、数字和下划线，并且必须以字母开头。

    **应看到**：列表中出现 `user/my_app` 并成为当前应用程序，编辑器打开它的 `main.c`。

2. **运行一次**：点击 **Build, Flash and Monitor**。

    **应看到**：IPRO Monitor 中出现 `I (…) APP: Hello from my_app`。

3. **修改一行代码**：在 `main.c` 中找到 `cmd_hello` 函数，把它打印的文字改成你自己的：

    ```c title="apps/user/my_app/main.c"
    static int cmd_hello(int argc, char **argv)
    {
        (void)argc;
        (void)argv;
        IPRO_LOGI(TAG, "Hello, Reef!");   /* 原来是 "Hello from my_app" */
        return 0;
    }
    ```

    保存（`Cmd+S`／`Ctrl+S`），再点击一次 **Build, Flash and Monitor**。

4. **确认改动已在开发板上**：Reef 启动后，在 IPRO Monitor 中输入 `hello`。

    **应看到**：

    ```text
    ipro />hello
    I (…) APP: Hello, Reef!
    ```

</div>

完成。`my_app` 位于 SDK 的 `apps/user/my_app`，之后的开发都从这里开始：添加功能、用 **Settings (Kconfig)…** 启用或关闭组件、用 **Pin Configuration…** 分配 GPIO，见[开发应用程序](../workbench/develop.md)。

## 命令行版（不用 Workbench） { #command-line }

macOS（Apple 芯片，macOS 26 及以上版本）与 Linux（x86-64）可以全部在终端中完成。命令都在同一个文件夹（例如主目录）中执行；接线与自检同上面的[第 4 步](#connect)与[第 6 步](#selftest)。

<div class="ipro-steps" markdown>

1. **安装构建工具**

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

2. **下载 SDK、工具链与 IntelProCube，并校验**

    === "macOS"

        ```bash
        curl -LO https://github.com/INTELPRO-INC/IPRO-SDK/releases/download/IPRO-SDK-V2.4.1/IPRO-SDK-V2.4.1.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-toolchain/releases/download/v14.2.1-20240816/IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz
        curl -LO https://github.com/INTELPRO-INC/ipro-cube/releases/download/v0.7.0.1/IntelProCube-0.7.0.1-macos-arm64.tar.gz
        shasum -a 256 IPRO-SDK-V2.4.1.tar.gz IPRO-toolchain-macos-arm64-14.2.1-20240816.tar.gz IntelProCube-0.7.0.1-macos-arm64.tar.gz
        ```

        **应看到**：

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

        **应看到**：

        ```text
        c491e0c80599eaaf2d256a2d20a397ced11410472e5fc2f2eb08b7fc0c027df9  IPRO-SDK-V2.4.1.tar.gz
        358484fd764a4398c16c0096a93a04d16145c31aba7d8607592ea123b54caaf9  IPRO-toolchain-linux-x64-14.2.1-20240816.tar.gz
        efc5765ca402d0af00b42489dd61a74481531875b871517af5c0bca9d7387df9  IntelProCube-0.7.0.1-linux-x64.tar.gz
        ```

    任何一个值不同时，重新下载那个文件。工具链较大：macOS 版 375 MB，Linux 版 1.3 GB。

3. **解压**：工具链放到 `/opt/toolchain`（SDK 默认从 `/opt/toolchain/riscv_ipro7/` 查找编译器，`sudo` 会要求输入你的登录密码），IntelProCube 放到 `~/ipro`。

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

    **应看到**：最后一行以 `riscv64-unknown-elf-gcc` 开头、版本为 14.2.1。用浏览器下载的 macOS 文件，解压前先执行 `xattr -d com.apple.quarantine <文件名>`，否则 macOS 会拦截其中的程序。

4. **构建出厂固件**

    ```bash
    cd IPRO-SDK-V2.4.1
    ./build_freertos.sh ipro7ai_reef_demo
    ```

    **应看到**（时间与路径因电脑而异）：

    ```text
    Project: ipro7ai_reef_demo  (platform/ipro7ai_reef_demo)

    → Building ipro7ai_reef_demo...
    ✓ Build succeeded (9s)
      Binary: <SDK>/apps/platform/ipro7ai_reef_demo/build/build_out/ipro7ai_reef_demo_IPRO7.bin (244 KB)
    ```

5. **找出探针的控制台串口**：接好探针与 Reef（[第 4 步](#connect)）后执行：

    === "macOS"

        ```bash
        ls /dev/cu.usbmodem*
        ```

        **应看到**两个名称，以 `02` 结尾的那个是控制台，以下写作 `/dev/cu.usbmodemXXXX`。

    === "Linux"

        ```bash
        ls /dev/ttyACM*
        ```

        **应看到**两个名称，编号较小的通常是控制台（没有其他 USB 串口设备时为 `/dev/ttyACM0`）；下一步烧录停在握手阶段时，改用另一个。打开串口时出现 `Permission denied`，请执行 `sudo usermod -aG dialout $USER` 后重新登录。

6. **烧录**：在 IntelProCube 文件夹中执行。IntelProCube 0.7.0.1 会经探针自动让 Reef 进入下载模式。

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

    SDK 如果不是解压在主目录中，把 `~/IPRO-SDK-V2.4.1` 换成它所在的位置。

    **应看到**：最后一行为 `[All Success]`。即使烧录失败，工具也会以 0 退出，只能通过这一行判断。

7. **打开控制台并自检**：以 115200 baud 打开同一个串口，按一下 Reef 的 SW2（RESET），出现启动信息后输入 `reef selftest`，结果同[第 6 步](#selftest)。

    === "macOS"

        ```bash
        screen /dev/cu.usbmodemXXXX 115200
        ```

        退出：按 ++ctrl+a++，再按 ++k++，回答 `y`。

    === "Linux"

        ```bash
        picocom -b 115200 /dev/ttyACM0
        ```

        退出：按 ++ctrl+a++，再按 ++ctrl+x++。没有 `picocom` 时用 `sudo apt install picocom` 安装。

</div>

在命令行中创建自己的应用程序，见[创建第一个自己的应用](../tutorials/first-own-app.md)。Windows 上不用 Workbench 时，改用 Online Setup，见 [Windows 安装与 VS Code](windows.md)。

## 故障速查 { #troubleshooting }

| 现象 | 原因 | 处理 |
|---|---|---|
| macOS 提示无法验证开发者 | 安装程序没有 Apple 的签名 | 在“系统设置 → 隐私与安全性”中点击 **仍要打开** |
| Windows 显示“Windows 已保护你的电脑” | 安装程序没有 Microsoft 的签名 | 点击 **更多信息** → **仍要运行** |
| **Environment** 中的 CMake 或构建程序显示红色（macOS） | macOS 上的构建工具不由 IDE 安装 | 执行 `xcode-select --install` 与 `brew install cmake ninja`，再点击 **Check Again** |
| **Python (menuconfig)** 显示红色 | 没有 kconfiglib | 按[第 2 步](#environment)安装，再点击 **Check Again** |
| 工具栏以琥珀色显示“no probe” | 电脑找不到 IPRO Debug Probe | 换一根支持数据传输的 USB 线，直接连接到电脑 |
| 绿色电源指示灯 LED2 不亮 | Reef 没有供电 | Reef 只能由 USB-C 供电，更换线缆或电源 |
| 烧录停在握手阶段，没有 `[All Success]` | 开发板没有进入下载模式，或串口被其他程序占用 | 关闭其他打开着串口的程序；手动进入下载模式：按住 SW1（BOOT），按一下 SW2（RESET），松开 SW1，再烧录一次 |
| 烧录成功但监视窗口没有输出 | 开发板仍在下载模式，或排线方向错误 | 按一下 SW2；确认排线两端引脚顺序对调 |
| 屏幕上是乱码 | 波特率不是 115200 | 以 115200、8N1 重新打开 |
| `[4/4] camera bus: no sensor` | 未接摄像头、排线未插好，或 SW7 不在 CAM | 拔掉 USB-C 后重新插好摄像头排线；SW7 拨到 CAM |
| 输入 `hello` 仍打印 `Hello from my_app` | 开发板运行的仍是修改前的固件 | 确认 `main.c` 已保存，再点击一次 **Build, Flash and Monitor** |

更多情况见 [IPRO Workbench 故障排除](../workbench/troubleshooting.md)与[烧录与串口](flash-and-monitor.md#troubleshooting)。

## 下一步 { #next-steps }

- [构建与烧录流程](../tutorials/build-and-flash.md)：修改代码、构建、烧录、查看控制台的日常循环。
- [测试你的应用](../tutorials/testing.md)：在主机与开发板上测试自己的应用。
- [第一个 BLE 应用](../tutorials/first-ble-app.md)：让 Reef 广播并让手机连接。
- [IPRO AI Teach](../teach/index.md)：无需编程，教 Reef 识别图像、声纹与传感信号。
- [IPRO7AI Reef EVK](../hardware/boards/reef-evk.md)：开发板的开关、引脚与扩展排针。
