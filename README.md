# Smartstuff ESPHome configurations

Use [ESPHome](https://esphome.io/) to bring readings from Smartstuff devices into
[Home Assistant](https://www.home-assistant.io/integrations/esphome/). A P1 dongle reads telegrams from
the P1 port of your smart meter. Depending on your meter and hardware, you can track electricity use,
power returned to the grid, voltage per phase, and gas or water consumption.

This repository contains the YAML files used to build the firmware. **If your dongle already runs ESPHome**,
connect it to your network and open **Settings → Devices & services** in Home Assistant. Look for the
discovered device or add the ESPHome integration using the dongle's IP address.

## Find your device

Check the model and hardware revision on your device before flashing. The **Ethernet P1 Dongle Pro**
and **Pro+ (P1EP)** use different configurations, even though their names are similar.

| Device | ESPHome configuration | Web installer |
| --- | --- | --- |
| P1 Dongle Pro (Wi-Fi) | [Standard](p1-dongle-pro.yaml) · [SMR 2.2](p1-dongle-pro-smr2_2.yaml) | [P1 Pro](https://install.smart-stuff.nl/p1p/) |
| Ethernet P1 Dongle Pro | [eth-dongle-pro.yaml](eth-dongle-pro.yaml) | [Ethernet Pro](https://install.smart-stuff.nl/p1e/) |
| Ethernet P1 Dongle Pro+ (P1EP) | [p1ep.yaml](p1ep.yaml) · [ORES variant](p1ep-ores.yaml) | [Ethernet Pro+](https://install.smart-stuff.nl/p1ep/) |
| Ultra series | [Ultra](ultra.yaml) · [Ultra V2](ultra-v2.yaml) · [Ultra X2](ultra-x2.yaml) | [Ultra](https://install.smart-stuff.nl/p1u/) |

Other configurations include the [W1MC Wi-Fi adapter](w1mc.yaml), [NRG Dongle Pro](nrg-dongle-pro.yaml),
[water meter reader](waterlezer.yaml) and [Modbus Dongle Pro](modbus-dongle-pro-dds519mr.yaml).

The installers offer a selection of prebuilt firmware. If your exact variant is missing, build the matching
YAML file instead of flashing a similar model.

## Install ESPHome over USB

1. Back up your settings and any stored meter history first. If you are switching from DSMR-API,
   download your RNG files before flashing. Changing firmware can erase data.
2. Connect the dongle to your computer with a USB data cable. Open the matching installer in Chrome or Edge.
3. Select the **ESPHome** option for your hardware and follow the prompts.
4. Connect Ethernet or set up Wi-Fi, then add the device in Home Assistant.

## Customise and update

To change sensors or settings, open ESPHome Device Builder and take control of the device if offered.
If you work from a local copy, keep the repository structure intact. Some configurations use shared
[packages](packages/) or [components](components/). Validate your configuration before installing it.

For example, to check and build the standard Ethernet Pro+ firmware from the repository root with the
[ESPHome CLI](https://esphome.io/guides/cli/) installed, run

```sh
esphome config p1ep.yaml
esphome compile p1ep.yaml
```

The standard P1EP firmware checks for updates every six hours. You choose when to install them.
**Installing a Smartstuff firmware update replaces your custom build.** To keep your changes, update
and install your own configuration through ESPHome Device Builder.

The [publish workflow](.github/workflows/publish.yml) builds firmware from selected YAML files on
`main` and publishes it to [gh-pages](https://github.com/mhendriks/esphome-p1/tree/gh-pages).
The [P1EP manifest](https://raw.githubusercontent.com/mhendriks/esphome-p1/gh-pages/p1ep-manifest.json)
lists the published version and firmware files.

## Troubleshooting

If the dongle is online but shows no readings, check the P1 cable and your meter's serial settings.
For example, the standard Wi-Fi P1 Pro configuration uses 115200 baud, while the SMR 2.2 variant uses 9600.

For hardware information, see the [Smartstuff documentation](https://docs.smart-stuff.nl/).
When [reporting an issue](https://github.com/mhendriks/esphome-p1/issues), include the device model,
hardware revision, YAML filename, ESPHome version and relevant logs. Remove credentials, meter identifiers
and personal data before posting.
