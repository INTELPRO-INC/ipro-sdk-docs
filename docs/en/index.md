---
template: home.html
title: IPRO SDK
description: "INTELPRO IPRO SDK documentation: build, flash and test BLE, LE Audio, AI, imaging and Wi-Fi (through the IPRO6S FIN card) applications step by step on the IPRO7AI Reef EVK V4.0."
hide:
  - navigation
  - toc
hero:
  release_text: "{sdk} released on {date}"
  release_link: reference/release-notes/
  title: The embedded SDK for IPRO chips
  lead: "One architecture for the IPRO7 and IPRO6 families: FreeRTOS and Zephyr, BLE 5.4 and LE Audio, Wi-Fi, on-device NPU AI and imaging."
  primary:
    text: Get started
    link: get-started/
  download_text: Download SDK
arch:
  chips_label: Chips
  chip_link_text: Chip specifications
  default: ipro7ai
  chips:
    - { id: ipro7, name: IPRO7, sdk: V2.4.1, link: hardware/chips/ipro7/, desc: "RISC-V wireless SoC with BLE 5.4 and LE Audio, 802.15.4, ISP and MJPEG." }
    - { id: ipro7ai, name: IPRO7AI, sdk: V2.4.1, link: hardware/chips/ipro7ai/, desc: "IPRO7 plus an NPU and in-package PSRAM; the SoC on the IPRO7AI Reef EVK V4.0." }
    - { id: ipro6s, name: IPRO6S, sdk: V2.4.1, link: hardware/chips/ipro6s/, desc: "RISC-V SoC with on-chip Wi-Fi and Bluetooth (LE 5.4 + BR/EDR); on the Reef it is the FIN Wi-Fi card in the microSD slot." }
  layers:
    - name: Applications
      items:
        - { title: Examples, link: examples/, chips: [ipro7, ipro7ai, ipro6s], desc: "The 49 shipped applications; the 9 that run on the Reef come with step-by-step pages, the 5 Thread and Classic Bluetooth applications with pages from their READMEs." }
        - { title: IPRO AI Teach, link: teach/, chips: [ipro7ai], desc: "The Reef's Edge AI firmware: teach the board images, voices and sensor signals with IPRO AI Studio." }
        - { title: Your application, wide: true, link: tutorials/first-own-app/, chips: [ipro7, ipro7ai, ipro6s], desc: "Start from a copy of the Reef's .config and pick components in it." }
    - name: Components
      items:
        - { title: BLE Host, link: guides/ble/, chips: [ipro7, ipro7ai, ipro6s], desc: "Zephyr v4.4 Bluetooth host, programmed through the bt_* API; on the IPRO6S also Classic Bluetooth (SPP, A2DP, AVRCP)." }
        - { title: BLE controller, link: guides/ble/, chips: [ipro7, ipro7ai, ipro6s], desc: "IPRO Bluetooth controller prebuilt libraries, chosen by connection count and features: LE 5.4 on IPRO7, LE 5.4 + BR/EDR on IPRO6S." }
        - { title: LE Audio / LC3, link: guides/audio/, chips: [ipro7, ipro7ai], desc: "BAP, CAP and the LC3 codec for unicast and broadcast audio." }
        - { title: AI runtime, link: guides/ai-npu/, chips: [ipro7ai], desc: "NPU inference runtime and the Edge AI platform: model store, input sources and preprocessing." }
        - { title: Camera & ISP, link: guides/camera/, chips: [ipro7, ipro7ai], desc: "DVP camera, ISP and hardware MJPEG, enough for a USB webcam." }
        - { title: IPRO NOW, link: guides/networking/#ipro-now, chips: [ipro6s], desc: "Sends data between IPRO6 boards directly in Wi-Fi frames, without an access point and without connecting; 20, 10 or 5 MHz bandwidth." }
        - { title: lwIP / mbedTLS, link: guides/networking/, chips: [ipro7, ipro7ai, ipro6s], desc: "TCP/IP stack and TLS." }
        - { title: Wi-Fi, link: hardware/chips/ipro6s/, chips: [ipro6s], desc: "The IPRO6S built-in Wi-Fi; MAC, wpa_supplicant and RF ship as prebuilt libraries." }
        - { title: SDIO Wi-Fi host, link: guides/networking/, chips: [ipro7, ipro7ai], desc: "Wi-Fi for the IPRO7 family through an IPRO6S over SDIO (the FIN card on the Reef)." }
        - { title: Thread, link: guides/thread-matter/, chips: [ipro7, ipro7ai, ipro6s], desc: "OpenThread on FreeRTOS: a Thread Border Router on the IPRO6S with an IPRO7 as its 802.15.4 radio co-processor, and Thread devices on IPRO7; also under Zephyr." }
    - name: RTOS
      items:
        - { title: FreeRTOS, link: guides/architecture/, chips: [ipro7, ipro7ai, ipro6s], desc: "The main development path; every example application builds on FreeRTOS." }
        - { title: Zephyr v4.4, link: guides/zephyr/, chips: [ipro7, ipro7ai], desc: "The SDK is also a Zephyr module, with the boards ipro7_evb and ipro7ai_evk (no Reef board in this release)." }
    - name: BSP & HAL
      items:
        - { title: HAL & drivers, link: reference/api/, chips: [ipro7, ipro7ai, ipro6s], desc: "Peripheral drivers and the HAL API." }
        - { title: Board config, link: hardware/boards/reef-evk/, chips: [ipro7, ipro7ai], desc: "The Reef's pinout, power and memory layout; the board is picked in .config." }
        - { title: Low power, link: guides/low-power/, chips: [ipro7, ipro7ai], desc: "PDS sleep and wake-up, retention planning." }
migrate_from:
  - "index.html"
---

## Start with the Reef { #boards }

<div class="grid cards" markdown>

-   :material-developer-board:{ .lg } **IPRO7AI Reef EVK V4.0** <span class="ipro-badge">The board</span>

    ---

    IPRO7AI development board with an OV5640 camera, PDM microphone, headset jack and speaker, microSD slot, RGB LED and a Raspberry Pi-style 40-pin header. Every step on this site is written for it.

    <span class="ipro-tag">IPRO7AI</span> <span class="ipro-tag">OV5640</span> <span class="ipro-tag">PDM mic</span> <span class="ipro-tag">DAC speaker</span> <span class="ipro-tag">microSD</span>

    [Specs and quick start](hardware/boards/reef-evk.md)

-   :material-brain:{ .lg } **IPRO AI Teach**

    ---

    Flash the Edge AI firmware `ipro_reef_teach`, collect samples and train in IPRO AI Studio, then deploy the model back to the board: image classification, speaker recognition and sensor classification.

    <span class="ipro-tag">NPU</span> <span class="ipro-tag">Image</span> <span class="ipro-tag">Voice</span> <span class="ipro-tag">Sensor</span>

    [The full workflow](teach/index.md)

-   :material-wifi:{ .lg } **Wi-Fi and RTSP**

    ---

    Plug the IPRO6S FIN card into the microSD slot, join Wi-Fi over SDIO and stream the camera over RTSP.

    <span class="ipro-tag">IPRO6S</span> <span class="ipro-tag">Wi-Fi</span> <span class="ipro-tag">RTSP</span>

    [Step-by-step tutorial](tutorials/wifi-rtsp.md)

</div>

The SDK also carries applications for the IPRO7 EVB, the IPRO7AI EVK and the IPRO6S EVK; they are listed under [Examples](examples/index.md#other-boards). Contact INTELPRO for those boards.

## Three steps to start { #quick-start }

New to the SDK? Follow [Start from Zero](get-started/from-zero.md) on one page: it uses IPRO Workbench, so there are no commands to remember. If you prefer the command line, the three steps below are all it takes.

<div class="ipro-quickstart" markdown>

<div class="ipro-steps" markdown>

1. **Set up your host**: download the RISC-V toolchain 14.2.1 and IntelProCube 0.7.0.1 from GitHub, install CMake 3.15 or later, GNU make and Python 3.8 or later, then download SDK V2.4.1 from the release page. [Installation](get-started/index.md)
2. **Build the out-of-box firmware**: from the SDK root run `make -C apps/platform/ipro7ai_reef_demo`; the image is `build/build_out/ipro7ai_reef_demo_IPRO7.bin`.
3. **Flash and self-test**: hold SW1 and press SW2 for download mode, flash with IntelProCube and check for `[All Success]`; on the U6 console (115200 baud) type `reef selftest` and watch the LED, speaker, SD card and camera pass in turn. [Full walkthrough](get-started/first-app-freertos.md)

</div>

<div class="ipro-term" data-typing>
<div class="ipro-term__bar"><span></span><span></span><span></span><em>IPRO7AI Reef EVK</em></div>
<pre><code><span class="ln c"># Build the out-of-box firmware</span>
<span class="ln"><span class="p">$ </span><span class="cmd">make -C apps/platform/ipro7ai_reef_demo</span></span>
<span class="ln c"># Flash (from the IntelProCube directory)</span>
<span class="ln"><span class="p">$ </span><span class="cmd">./ipro_iot_tool_macos --chipname ipro7 --chip-variant IPRO7AI ...</span></span>
<span class="ln ok">[All Success]</span>
<span class="ln c"># After reset, on the U6 console (115200 baud)</span>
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

## More resources { #resources }

<div class="ipro-links" markdown>

- [:material-monitor-dashboard: **IPRO Workbench**](workbench/index.md)<br>The IPRO development environment: set up the tools, build, flash, monitor and debug in one window
- [:material-brain: **IPRO AI Teach**](teach/index.md)<br>Install IPRO AI Studio, flash the Edge AI firmware and teach the Reef images, voices and sensor signals
- [:material-school-outline: **Tutorials**](tutorials/index.md)<br>Build and flash, your first application, testing, BLE, LE Audio, the webcam and Wi-Fi
- [:material-view-grid-outline: **Examples**](examples/index.md)<br>The 49 shipped applications; the 9 that run on the Reef come with steps
- [:material-code-tags: **API Reference**](reference/api/index.md)<br>Platform, HAL, BLE controller and AI runtime interfaces
- [:material-console: **Tool Command Lines**](reference/tools.md)<br>Build script, flashing, serial console, OTA and Teach tools
- [:material-help-circle-outline: **FAQ**](reference/faq.md)<br>Common questions about building, flashing, BLE and networking

</div>

## What's new in V2.4 { #whats-new }

- **V2.4.1: IPRO NOW and the IPRO6M EVK.** [IPRO NOW](guides/networking.md#ipro-now) sends data straight between IPRO6 boards without an access point; for the IPRO6M EVK there is the image link `ipro6m_evk_imagelink` (camera to LCD at 30 fps), the Bench Kit `ipro6m_evk_bench` and a board library.
- **V2.4.1: new tools for IPRO Workbench.** [802.15.4 packet capture](guides/thread-matter.md#sniffer) with `ipro7_154_sniffer`, and [dictionary logging](reference/debugging.md#dictionary-log); the screens on the computer come with IPRO Workbench 0.4.0, released after this SDK.
- **V2.4.1 fixes**: the IPRO7 security engine (secp256k1 signatures, ECDH, TRNG, modular exponentiation, SHA, GCM), USB, the shell, low-power wake-up, and IPRO6 Wi-Fi.
- **V2.4.0: Thread on FreeRTOS.** OpenThread ships as source. `ipro6s_thread_border_router` connects a Thread 1.4 network to Wi-Fi on the IPRO6S EVK; one Reef V4 runs its radio co-processor `ipro7_uart_rcp`, another the Thread device `ipro_thread_ftd_cli`. See [Thread Border Router](guides/thread-matter.md#border-router).
- **Classic Bluetooth on the IPRO6S**: the IPRO6S Bluetooth controller (LE 5.4 + BR/EDR) ships as prebuilt libraries under the same Zephyr v4.4 host as IPRO7, with the examples `ipro6s_bt_spp` (Serial Port Profile) and `ipro6s_bt_a2dp_sink` (A2DP speaker with AVRCP). See [IPRO6S Classic Bluetooth](guides/ble.md#ipro6s-btdm).
- **IPRO6S Wi-Fi and iperf fixes**: association, transmit and link-loss fixes in the Wi-Fi MAC, and iperf TCP and UDP fixes. Rebuild your IPRO6S applications.
- The Thread and Classic Bluetooth examples added in V2.4.0 are checked by building only; they have not been run on a board yet.
- **49 applications**: 41 for IPRO7, 8 for the IPRO6 series. Everything else is in the [Release Notes](reference/release-notes.md#v2-4-1), along with what was new in V2.4.0 and V2.3.
