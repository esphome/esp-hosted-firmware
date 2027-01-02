# ESP-Hosted Firmware

Pre-built [ESP-Hosted](https://github.com/espressif/esp-hosted) co-processor firmware binaries for use with ESPHome's [ESP32 Hosted](https://esphome.io/components/esp32_hosted/) component.

For full documentation, see the [ESP32 Hosted Update](https://esphome.io/components/update/esp32_hosted/) page.

## ESP-NOW support

These binaries are the stock ESP-Hosted slave **plus a small overlay that adds ESP-NOW to the host↔co-processor link**. Upstream ESP-Hosted proxies `esp_wifi.h` but not `esp_now.h` (Espressif tracking issue [esp-hosted-mcu#19](https://github.com/espressif/esp-hosted-mcu/issues/19)), so a radio-less host such as the ESP32-P4 cannot use ESP-NOW through the co-processor out of the box. The overlay bridges the native `esp_now_*` API over ESP-Hosted's CustomRpc channel, letting ESPHome's `espnow` component run unmodified on a hosted host. It was validated on real hardware (ESP32-P4 + ESP32-C6) on 2026-07-20.

The overlay lives in [`slave-overlay/`](slave-overlay/). On ESP-Hosted 2.x it is injected into each CI build by [`apply-overlay.sh`](apply-overlay.sh) and only applies to **≥ 2.8.1** (when the CustomRpc "peer data transfer" channel was added); older versions build as the unmodified stock slave. On ESP-Hosted 3.x the directory is a complete ESP-IDF component and is copied straight into the project's `components/`.

> **Wire-protocol coupling.** `slave-overlay/esp_now_hosted_rpc.h` is the on-the-wire contract and must stay byte-identical to the copy the ESPHome host shim (the `esp_now_hosted` half of the `esp32_hosted` component) uses. If the protocol changes, update **both** copies together.

## Supported Targets

Only targets supporting SDIO transport are built:

| Target | SDIO | Status |
|--------|:----:|--------|
| ESP32 | Yes | Built |
| ESP32-C5 | Yes | Built |
| ESP32-C6 | Yes | Built |
| ESP32-C61 | Yes | Built |

## OpenThread RCP (ESP32-H2)

The [ESP Thread Border Router/Zigbee Gateway Board](https://docs.espressif.com/projects/esp-thread-br/en/latest/hardware_platforms.html)
pairs an ESP32-S3 host with an ESP32-H2-MINI-1 that acts as an OpenThread
**radio co-processor (RCP)** for IEEE 802.15.4. The H2 does not run ESP-Hosted;
it runs ESP-IDF's [`ot_rcp`](https://github.com/espressif/esp-idf/tree/master/examples/openthread/ot_rcp)
example, which every release builds alongside the ESP-Hosted binaries, using the
same ESP-IDF version. The board's settings are in
[`ot-rcp/sdkconfig.defaults.thread_br`](ot-rcp/sdkconfig.defaults.thread_br):

| Signal | ESP32-S3 (host) | ESP32-H2 (RCP) |
|--------|-----------------|----------------|
| UART (host TX → RCP RX) | GPIO18 | GPIO23 |
| UART (host RX ← RCP TX) | GPIO17 | GPIO24 |
| RCP reset | GPIO7 | EN |
| RCP boot | GPIO8 | GPIO9 |

The UART runs at 460800 baud, 8N1, with no flow control. External (PTA) coexistence is
left disabled, which is the board's default.

Each release contains:

| File | Use |
|------|-----|
| `ot_rcp_esp32h2.bin` | Bootloader, partition table and app merged into one image. Flash it at `0x0` through the H2's own USB-C port (USB1): `esptool.py --chip esp32h2 write_flash 0x0 ot_rcp_esp32h2.bin` |
| `rcp_image_esp32h2.bin` | The same firmware packed in [`esp_rcp_update`](https://github.com/espressif/esp-thread-br/tree/main/components/esp_rcp_update)'s image format. The host uses it to reflash the RCP over the UART and the reset/boot lines. This is the file the `esp32h2.json` manifest points to. |
| `rcp_version_esp32h2` | The RCP version string the firmware reports over Spinel |

To build it locally from an exported ESP-IDF environment:

```sh
bash ./ot-rcp/build-ot-rcp.sh esp32h2 out/
```

## Usage

Pre-built firmware binaries and manifests are available at [esphome.github.io/esp-hosted-firmware](https://esphome.github.io/esp-hosted-firmware/).

### HTTP Mode (Recommended)

Automatically fetch and update firmware from the manifest:

```yaml
http_request:

update:
  - platform: esp32_hosted
    type: http
    source: https://esphome.github.io/esp-hosted-firmware/manifest/esp32c6.json
    update_interval: 6h
```

### Embedded Mode

Embed the firmware binary into your device's flash:

1. Download the firmware binary from the [GitHub Page](https://esphome.github.io/esp-hosted-firmware/)
2. Place the `.bin` file in your ESPHome configuration directory
3. Generate the SHA256 hash (see below)
4. Configure the update component:

```yaml
update:
  - platform: esp32_hosted
    type: embedded
    path: network_adapter_esp32c6.bin
    sha256: de2f256064a0af797747c2b97505dc0b9f3df0de4f489eac731c23ae9ca9cc31
```

### First-Time Flashing

The `network_adapter_<target>.bin` files hold the firmware only. They update a co-processor that already runs ESP-Hosted, through the host, and do not boot when written to a blank chip.

For a blank co-processor, use `network_adapter_<target>.factory.bin`. It also holds the bootloader and the partition table, and is written at offset `0x0` over the co-processor's own serial port, for example with [web.esphome.io](https://web.esphome.io) or esptool:

```sh
esptool --chip esp32c6 write-flash 0x0 network_adapter_esp32c6.factory.bin
```

Older releases have no factory image.

## Building Custom Firmware

To build firmware locally, you'll need to set up the ESP-IDF environment. Use
the ESP-IDF release that ESPHome recommends for the host, which is what CI
builds with:

```sh
# Clone and setup ESP-IDF
git clone -b vx.y.z --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh esp32c6  # or your target
source export.sh      # for Linux/macOS
export.bat            # for Windows
cd ..

# Create project from ESP-Hosted example
idf.py create-project-from-example "espressif/esp_hosted==2.9.3:slave"

# Inject the ESP-NOW overlay (no-op on ESP-Hosted < 2.8.1)
./apply-overlay.sh slave

cd slave/

# Build for your target
idf.py set-target esp32c6  # or your target
idf.py build

# Output: build/network_adapter.bin
```

To build the *stock* slave without ESP-NOW, simply skip the `apply-overlay.sh` step.

For ESP-Hosted 3.x there is no `slave` example. The equivalent Wi-Fi + BT (VHCI)
co-processor project is `bluetooth/esp_hosted_nimble/bleprph_wifi_coex/cp`
(3.0.6 and newer; earlier 3.x releases are not supported), which produces
`build/eh_cp_bt_wifi_hosted_hci_mcu.bin`. 3.x needs ESP-IDF 5.5 or newer (CI
uses the release ESPHome recommends). The ESP-NOW overlay applies to 3.x too:
`slave-overlay/` is a complete ESP-IDF component there, so instead of running
`apply-overlay.sh` just copy it into the project's `components/` directory.

```sh
idf.py create-project-from-example --path coprocessor "espressif/esp_hosted==3.1.0:bluetooth/esp_hosted_nimble/bleprph_wifi_coex/cp"
mkdir -p coprocessor/components
cp -r slave-overlay coprocessor/components/esp_now_hosted
cd coprocessor/
# The 3.x project sets no version; ESPHome compares it with the co-processor's
echo 3.1.0 > version.txt
idf.py set-target esp32c6
idf.py build
```

The 3.x CI builds also enable WPA2 Enterprise (EAP), which the stock
co-processor example leaves out to save flash. This is the co-processor half
only: the host must also be built with
`CONFIG_ESP_HOSTED_HOST_FEAT_WIFI_EXT_ENT=y`. ESPHome does not set that yet,
so its `wifi:` `eap:` option does not work through the co-processor until it
does.

To match the CI builds in a custom build, add these to the project's
`sdkconfig.defaults` before running `idf.py set-target`, replacing the
example's `CONFIG_ESP_WIFI_ENTERPRISE_SUPPORT=n` line. `set-target` writes
`sdkconfig` from the defaults, so if it has already run, delete `sdkconfig`
and run it again:

```
CONFIG_ESP_WIFI_ENTERPRISE_SUPPORT=y
CONFIG_ESP_HOSTED_CP_FEAT_WIFI_EXT_ENT=y
```

After building, copy the firmware to your ESPHome configuration directory:

```sh
cp build/network_adapter.bin /path/to/your/esphome/config/
```

### Generating SHA256 Hash

For embedded mode, you need the SHA256 hash of your firmware binary:

```sh
# Linux/macOS
sha256sum network_adapter.bin

# Windows PowerShell
Get-FileHash -Algorithm SHA256 network_adapter.bin

# Windows Command Prompt
certutil -hashfile network_adapter.bin SHA256
```

## Versioning

Releases are tagged with the ESP-Hosted version used (e.g., `v2.7.0`).

## License

The ESP-Hosted firmware is licensed under the Apache License 2.0. See the [ESP-Hosted repository](https://github.com/espressif/esp-hosted) for details.
