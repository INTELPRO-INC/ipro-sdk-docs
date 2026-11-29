---
title: "Thread & Matter"
description: Thread and Matter in this release — the IPRO6S Thread Border Router and the Reef V4 Thread applications (FreeRTOS), OpenThread under Zephyr RTOS on the IPRO7 EVB, what to check before integrating, and the Matter outlook
migrate_from:
  - "matter-thread.html"
not_migrated:
  - "matter-thread.html#npu-embedding-stream"
---

# Thread & Matter

Thread runs under both FreeRTOS and Zephyr RTOS. Under FreeRTOS the SDK ships OpenThread as source and IPRO7's IEEE 802.15.4 MAC as a prebuilt library: an IPRO6S runs a Thread Border Router that connects the Thread network to a Wi-Fi network, and IPRO7AI Reef EVK V4.0 boards run its radio co-processor (RCP) and a Thread device. Under Zephyr RTOS, Zephyr's OpenThread runs on the SDK's 802.15.4 driver. The release has no Matter stack.

!!! abstract "At a glance"
    - **Thread (FreeRTOS)**: OpenThread (Thread 1.4) as source in `components/wireless/thread`. `ipro6s_thread_border_router` (IPRO6S EVK, `defconfig_evk`), `ipro7_uart_rcp` and `ipro_thread_ftd_cli` (Reef V4, `defconfig_reef`) form a complete Border Router setup.
    - **Thread Border Router**: the IPRO6S runs the OpenThread host, uses an RCP on a Reef V4 over UART (Spinel) and reaches the IP network over Wi-Fi; Wi-Fi and Thread are set up from the console. It is a reference design, not a Thread-certified product.
    - **Thread (Zephyr RTOS)**: sample board `ipro7_evb`. Configuration fragments for Zephyr's OpenThread shell sample ship in `zephyr/samples/ieee802154_shell/`.
    - **Matter**: not included in V2.4.1 — no Matter stack, applications or build commands. Contact INTELPRO.
    - Nothing on this page implies that the release is Thread or Matter certified.

## Delivery status { #overview }

| Item | In this release |
|---|---|
| Matter stack and applications | Not included |
| Thread (OpenThread) | FreeRTOS: IPRO6S (Border Router host) and IPRO7 (RCP and Thread device on the Reef V4); Zephyr RTOS: sample board `ipro7_evb` |
| Thread Border Router | `ipro6s_thread_border_router`: IPRO6S EVK with a Reef V4 as RCP, Wi-Fi backbone; reference design, not Thread certified |
| IEEE 802.15.4 radio | IPRO7: prebuilt MAC library for FreeRTOS (`components/wireless/ieee802154/lib/libieee802154.a`); Zephyr driver with prebuilt MAC and RF libraries |
| BLE (usable for commissioning) | Available under FreeRTOS and Zephyr, not integrated with Matter |

## Thread Border Router (IPRO6S, FreeRTOS) { #border-router }

The IPRO6S runs the OpenThread host (Thread 1.4, FTD) and the Wi-Fi station. A first Reef V4 runs the OpenThread RCP, the Border Router's 802.15.4 radio, connected over UART with the Spinel protocol; a second Reef V4 runs a Thread device, so you can check every step on the bench.

```mermaid
flowchart LR
  PC["Computer"] --- AP["Wi-Fi access point"]
  AP -- "Wi-Fi" --- BR["IPRO6S EVK<br/>ipro6s_thread_border_router"]
  BR -- "UART (Spinel)" --- RCP["Reef V4 #1<br/>ipro7_uart_rcp"]
  RCP -. "Thread" .- DEV["Reef V4 #2<br/>ipro_thread_ftd_cli"]
```

| Board | Application | Configuration | Role |
|---|---|---|---|
| IPRO6S EVK (V1.0 or V2 board) | [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md) | `defconfig_evk` | Border Router: OpenThread host, Wi-Fi station, Border Routing, mDNS / SRP, Border Agent |
| Reef V4 #1 | [`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md) | `defconfig_reef` | RCP: the Border Router's 802.15.4 radio |
| Reef V4 #2 | [`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md) | `defconfig_reef` | Thread device: router / end device with the OpenThread CLI |

You also need a console cable for each board (an IPRO Debug Probe or a 3.3 V USB-serial adapter), 3 female-female jumper wires, a 2.4 GHz WPA2-Personal access point that the computer joins too, and IntelProCube 0.7.0.1 or later (`<ICUBE>` below). Leave the microSD slot of Reef V4 #1 empty: the RCP's UART pins are also the slot's power-switch and card-detect pins.

### Wiring { #br-wiring }

UART1 of the IPRO6S, 1,000,000 baud, 8N1, no flow control; TX goes to RX:

| Signal | IPRO6S EVK V1.0 board (H1) | IPRO6S EVK V2 board (J_GPIO) | Reef V4 #1 (J_IO) |
|---|---|---|---|
| BR TX → RCP RX | pin 3 (GPIO1) | pin 11 (GPIO1) | pin 15 (GPIO15) |
| BR RX ← RCP TX | pin 1 (GPIO0) | pin 10 (GPIO0) | pin 13 (GPIO14) |
| GND | pin 2 | pin 2 | pin 14 |

Connect each board's console as its user guide shows: the EVK's J_UART and each Reef's U6.

### Build, flash and connect { #br-setup }

<div class="ipro-steps" markdown>

1. **Build the three applications** from the SDK root

    ```bash
    make -C apps/networking/thread/ipro6s_thread_border_router DEFCONFIG=defconfig_evk
    make -C apps/networking/thread/ipro7_uart_rcp DEFCONFIG=defconfig_reef
    make -C apps/networking/thread/ipro_thread_ftd_cli DEFCONFIG=defconfig_reef
    ```

    Each build ends with the linker's memory table, then `Built target`. The images, under `apps/networking/thread/`, are `ipro6s_thread_border_router/build_evk/build_out/ipro6s_thread_border_router_IPRO6.bin` (about 1.5 MB), `ipro7_uart_rcp/build_reef/build_out/ipro7_uart_rcp_IPRO7.bin` and `ipro_thread_ftd_cli/build_reef/build_out/ipro_thread_ftd_cli_IPRO7.bin`.

2. **Flash both Reefs**: put the Reef in download mode (hold SW1 BOOT, press and release SW2 RESET, release SW1), then from `<ICUBE>` (on Linux the tool is `./ipro_iot_tool_linux`):

    ```bash
    ./ipro_iot_tool_macos --chipname ipro7 --chip-variant IPRO7AI \
        --port /dev/cu.usbserial-XXXX --baudrate 921600 \
        --pt chips/ipro7/partition/partition_cfg_2M.toml \
        --firmware <SDK>/apps/networking/thread/ipro7_uart_rcp/build_reef/build_out/ipro7_uart_rcp_IPRO7.bin
    ```

    Use the `ipro_thread_ftd_cli` image for Reef V4 #2. The tool exits 0 even when flashing fails: only `[All Success]` at the end means success.

3. **Flash the IPRO6S EVK** through the IPRO Debug Probe's UART port, the one whose name ends in `02`; the tool puts the chip in download mode through the probe:

    ```bash
    ./ipro_iot_tool_macos --chipname ipro6 --chip-variant IPRO6S \
        --port /dev/cu.usbmodemXXXX02 --baudrate 2000000 \
        --pt chips/ipro6/partition/partition_cfg_fw_direct.toml \
        --firmware <SDK>/apps/networking/thread/ipro6s_thread_border_router/build_evk/build_out/ipro6s_thread_border_router_IPRO6.bin
    ```

    The output ends with `[All Success]`. The Wi-Fi profile and the Thread network live at flash address 0x1F8000, outside the firmware partition, so flashing a new Border Router image keeps them.

4. **Start the three boards**: open three consoles at 115200 baud. Press SW2 on Reef V4 #1; it prints

    ```text
    IPRO7 OpenThread UART RCP: UART1 TX=GPIO14 RX=GPIO15 @ 1000000
    ```

    and nothing more. Press SW2 on Reef V4 #2; it prints `IPRO Thread FTD CLI Application` and `THREAD_DSET: applying compiled-in defaults (first boot)` and starts the network `IPRO-Thread` on channel 15; after a few seconds `ot state` answers `leader`. The flashing tool has already reset the EVK (press its RESET to restart it later); within a few seconds the Border Router finds the RCP:

    ```text
    IPRO6S RCP host ready, Thread version 5
    ```

    Version 5 is Thread 1.4.

5. **Connect to Wi-Fi and save the profile** on the Border Router's console:

    ```text
    ipro /> wifi_sta_connect <SSID> <password>
    ipro /> br_wifi_save
    ```

    The first command prints `Backhaul: Wi-Fi address acquired` after a few seconds; `br_wifi_save` prints `Save result=0 (0=stored)`, and the Border Router reconnects by itself after a reboot. The profile is stored without encryption; `br_wifi_clear` removes it.

6. **Join the Thread network** with the same parameters as the Thread device. These are the demo values compiled into `ipro_thread_ftd_cli`, for a bench only; replace `<extended PAN ID>` with `dead00beef00cafe` and `<network key>` with `00112233445566778899aabbccddeeff`: <!-- redline-ignore: commit-hash -->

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

    Each command answers `Done`. The Border Router attaches as `child` first; within about two minutes `ot state` shows `router` (or `leader`).

7. **Check Border Routing**:

    ```text
    ipro /> ot br state
    running
    Done
    ipro /> ot br omrprefix
    Local: fd5a:3d1b:9e2c:1::/64
    ```

    The Border Router generates the prefix, so yours differs. Thread devices are reached from the Wi-Fi network at addresses in this OMR prefix.

8. **Ping the Thread device from the computer**: on Reef V4 #2 type `ot ipaddr` and take the address that starts with the OMR prefix, then on a computer on the same Wi-Fi network run

    ```bash
    ping6 -c 5 <OMR address>      # macOS
    ping -6 -c 5 <OMR address>    # Linux
    ```

    You should see five replies. macOS installs the route by itself; on Linux first run `sudo sysctl -w net.ipv6.conf.wlan0.accept_ra_rt_info_max_plen=64` (replace `wlan0` with your Wi-Fi interface) and wait up to a minute for the next router advertisement. Type `reboot` on the Border Router: it reconnects to Wi-Fi with the saved profile and resumes the Thread network (`Backhaul: Thread resume result=0`).

</div>

| Symptom | Cause | Fix |
|---|---|---|
| `IPRO6S BR up without Thread: RCP failure (rcp_status)` | The Border Router got no Spinel reply | Check the TX→RX crossing and GND; Reef V4 #1 runs `ipro7_uart_rcp` built from `defconfig_reef`, printed its banner and has no microSD card; reset Reef V4 #1, then the Border Router |
| `ot state` stays `detached` | Different network parameters, or the Thread device is not running | Compare `ot dataset active` on both boards: channel, PAN ID, extended PAN ID and network key must match |
| The Border Router gets a reply, the computer does not | The computer has no route to the OMR prefix | macOS: wait for the next router advertisement or turn Wi-Fi off and on; Linux: the `accept_ra_rt_info_max_plen` setting above; check that the access point does not block IPv6 multicast between Wi-Fi clients |

The full steps, console commands and configuration keys are on [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md), [`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md) and [`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md).

## 802.15.4 packet capture { #sniffer }

From V2.4.1, `apps/networking/thread/ipro7_154_sniffer` turns an IPRO7 board into an 802.15.4 packet capture device. It only receives and never transmits (auto-ACK off, promiscuous mode), so it does not disturb the network it listens to. It sends every frame it receives, with its channel, RSSI, LQI and timestamp, to the computer as binary records over the console UART. Frames with a bad FCS are kept by default, and Wireshark marks them.

<div class="ipro-steps" markdown>

1. **Build**: `make -C apps/networking/thread/ipro7_154_sniffer`; the image is `build/build_out/ipro7_154_sniffer_IPRO7.bin`.

2. **Flash** it like any other application; on the Reef V4, use `--chip-variant IPRO7AI` and IntelProCube's `partition_cfg_2M.toml`.

3. **The console runs at 2,000,000 baud** (`CONFIG_PLATFORM_UART_BAUDRATE`); opened at 115200 it shows only garbage.

4. **Capture**: in IPRO Workbench 0.4.0, open **IPRO → 802.15.4 Packet Capture (Wireshark)…**, choose the probe's UART port and the channel, then click **Start Capture** and **Stop**. The file is saved as `~/IPRO/captures/802154-ch<N>-<date>-<time>.pcapng` and opens in Wireshark when it is installed. IPRO Workbench 0.4.0 is released after SDK V2.4.1; until then, the capture stream format (sync word `A5 15`, CRC-16/CCITT-FALSE) is in the application's README, so you can write your own reader.

</div>

| Console command | What it does |
|---|---|
| `sniff start [11-26]` | Starts capturing (optionally on the given channel) |
| `sniff stop` | Stops and turns the receiver off |
| `sniff ch <11-26>` | Changes the channel, also while capturing |
| `sniff status` | Prints the status |
| `sniff badfcs on\|off` | Whether to keep frames with a bad FCS (default on) |

## OpenThread (Zephyr RTOS) { #openthread }

```mermaid
flowchart TB
  A["OpenThread<br/>(Zephyr module)"] --> B["Zephyr IEEE 802.15.4 driver<br/>zephyr/drivers/ieee802154"]
  B --> C["802.15.4 MAC and RF prebuilt libraries<br/>lib/zephyr/"]
  C --> D["IPRO7 radio"]
```

The RF driver and the 802.15.4 MAC link as prebuilt libraries (`components/wireless/rf/ipro7_rf/lib/zephyr/`, `components/wireless/ieee802154/lib/zephyr/`). OpenThread is a Zephyr module on the `west.yml` allow-list.

The SDK adds configuration fragments to Zephyr's own `samples/net/openthread/shell`:

| File (`zephyr/samples/ieee802154_shell/`) | Contents |
|---|---|
| `ot.conf` | Thread 1.4, the OpenThread CLI ping sender, the radio timestamps and timed transmit that CSL needs, stack sizes, and the RF crystal trim |
| `csl.conf` | Layered on `ot.conf`: a CSL receiver (sleepy end device), the CSL period and timeout, and the driver's frame trace |
| `app.overlay` | Enables the `ieee802154` node and makes it the default 802.15.4 device |

```ini title="zephyr/samples/ieee802154_shell/ot.conf (excerpt)"
CONFIG_OPENTHREAD_THREAD_VERSION_1_4=y
CONFIG_OPENTHREAD_PING_SENDER=y
CONFIG_NET_PKT_TIMESTAMP=y
CONFIG_NET_PKT_TXTIME=y
CONFIG_SOC_IPRO7_XTAL_CAPCODE=165
```

```ini title="zephyr/samples/ieee802154_shell/csl.conf (excerpt)"
CONFIG_OPENTHREAD_CSL_RECEIVER=y
CONFIG_IEEE802154_IPRO_OT_CSL_PERIOD_US=500000
CONFIG_IEEE802154_IPRO_OT_CSL_TIMEOUT_S=20
```

!!! warning "The RF crystal trim depends on the board"
    `CONFIG_SOC_IPRO7_XTAL_CAPCODE=165` in `ot.conf` was measured on IPRO7 EVBs. On another board, measure with `ipro154 xtal` and `ipro154 cfo` and set your own value: a large frequency error hurts links with other Thread devices.

## Try it on the IPRO7 EVB { #reference-apps }

The Zephyr Thread samples need the IPRO7 EVB; for Thread on the Reef V4, see [Thread Border Router](#border-router). On an IPRO7 EVB:

<div class="ipro-steps" markdown>

1. **Create the workspace**: run `tools/zephyr/bootstrap.sh` and `source zephyr-workspace/env.sh`, as in [Zephyr RTOS](zephyr.md#workspace).

2. **Build the OpenThread shell** (in `zephyr-workspace/`; `<SDK>` is the absolute path of the SDK root)

    ```bash
    west build -b ipro7_evb zephyr/samples/net/openthread/shell -d build/ot -- \
        -DEXTRA_CONF_FILE=<SDK>/zephyr/samples/ieee802154_shell/ot.conf \
        -DEXTRA_DTC_OVERLAY_FILE=<SDK>/zephyr/samples/ieee802154_shell/app.overlay
    ```

    To try a CSL receiver, add `csl.conf` to `EXTRA_CONF_FILE` as well.

3. **Flash**: `west flash -d build/ot`; without a probe add `-- --boot shell` or `-- --boot manual` (see [Zephyr RTOS](zephyr.md)).

4. **Use it**: open the console with `../tools/zephyr/monitor.sh --port /dev/cu.usbserial-XXXX` (2,000,000 baud) and drive the OpenThread CLI with the `ot` command. Forming or joining a network needs another Thread device or a Border Router.

</div>

To test raw 802.15.4 traffic only, build the SDK's `ieee802154_shell` sample (Zephyr's IEEE 802.15.4 and network shells):

```bash
west build -b ipro7_evb ../zephyr/samples/ieee802154_shell -d build/154
```

The driver adds `ipro154` debug commands:

| Command | Purpose |
|---|---|
| `ipro154 stats` | Driver and HAL counters |
| `ipro154 clk` | Radio clock rate against the kernel clock |
| `ipro154 cfo` | Per-sender frequency offset, SFD correlation and RSSI |
| `ipro154 xtal` | RF crystal trim |
| `ipro154 crc` | Count CRC-failed frames in the HAL counters |
| `ipro154 trace` | HAL frame trace (`on` / `off` / `clear` / `dump`) |

`tools/zephyr/csl_pcap.py` analyzes CSL timing in an 802.15.4 sniffer capture.

## Before you integrate { #configuration }

- **RTOS**: FreeRTOS applications use the OpenThread in `components/wireless/thread`; start from the closest shipped application: `ipro_thread_ftd_cli` for an IPRO7 Thread device, `ipro7_uart_rcp` for an RCP, `ipro6s_thread_border_router` for an IPRO6S Border Router. Zephyr RTOS uses Zephyr's OpenThread; if the product also needs low power, a camera, USB or the NPU, check their status under Zephyr first ([Zephyr RTOS](zephyr.md)).
- **Board**: Zephyr boards in this release are the IPRO7 EVB and the IPRO7AI EVK; a product board needs its own board definition.
- **Low power**: Zephyr does not put the SoC into PDS or HBN in this release. `csl.conf` shows CSL timing behavior; it does not mean the device reaches sleep-level current.
- **RF crystal**: set and verify `CONFIG_SOC_IPRO7_XTAL_CAPCODE` for each board design.
- **Border Router and commissioning**: `ipro6s_thread_border_router` is a reference design, not Thread certified; its configuration in this release takes the Wi-Fi and Thread network parameters from the console and stores the Wi-Fi profile in flash without encryption. The network key compiled into `ipro_thread_ftd_cli` is a public demo value, for bench use only. Plan for how network credentials are provisioned and how they are stored securely.
- **Resources**: check the flash and RAM budget, persistent storage, the entropy source (`CONFIG_ENTROPY_GENERATOR`) and the update path (MCUboot; see [OTA Updates](ota.md)).
- **Validation order**: board drivers, the radio link, IP transport and secure storage first; then protocol integration, commissioning, recovery after reboot and interoperability.

## Matter outlook { #matter-architecture }

Matter is an IP application protocol that runs over Wi-Fi, Ethernet or Thread and uses BLE for commissioning. This release has components for each transport — Wi-Fi through an IPRO6S and Ethernet under FreeRTOS ([Networking](networking.md)), Thread under FreeRTOS and Zephyr (with an IPRO6S Border Router under FreeRTOS), BLE under both — but no Matter stack, commissioning flow, device attestation certificates or Matter OTA. Having the transports is not Matter integration. For Matter plans and timing, contact INTELPRO.

## Related documents { #related }

- [`ipro6s_thread_border_router`](../examples/ipro6s_thread_border_router.md), [`ipro7_uart_rcp`](../examples/ipro7_uart_rcp.md), [`ipro_thread_ftd_cli`](../examples/ipro_thread_ftd_cli.md): the three applications of the Border Router setup in full.
- [IPRO6S](../hardware/chips/ipro6s.md): IPRO6S applications, configurations and flashing.
- [Zephyr RTOS](zephyr.md): workspace, flashing, features and limitations.
- [Networking](networking.md): lwIP, Wi-Fi through the IPRO6S FIN card on the Reef, Ethernet.
- [BLE Development](ble.md): the BLE host and controller.
