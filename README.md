# InkStorm Solo

> **Standalone weather firmware for e-ink readers** — turns an Xteink X3/X4
> into a dedicated e-ink weather station. No reader, no dual boot: the device
> boots straight into the InkStorm weather app.

<p align="center">
  <img src="./docs/images/inkstorm-logo.png" alt="InkStorm Logo" width="200"/>
</p>

## What is this?

InkStorm Solo is a single, universal firmware image. On boot the device
auto-detects whether it is running on an **Xteink X3** or **X4** and launches
the weather app. It is built on the
[CrossInk](https://github.com/uxjulia/CrossInk) / [FreeInk](https://github.com/Free-Ink/freeink-sdk)
firmware foundation, with the e-reader, bookshelf, and settings menu removed —
only the weather app and its support activities remain in the image.

- The device **stays awake indefinitely** — it is a weather station, always on.
- **Sleep only happens when you ask for it**: holding the power button
  (CrossInk-style long press) puts the device to sleep; the e-ink panel keeps
  showing the last weather frame. Press and hold again to wake.
- The **power button options and the "Launch CrossInk" menu item are gone** —
  there is no other firmware to boot into.

## InkStorm Weather

The InkStorm weather app shows local weather directly on your e-ink device.
Weather data comes from **[Open-Meteo](https://open-meteo.com/)** — it is
already configured in this build, with **no API key needed**. Just open the
weather app's settings and enter your **city or ZIP code** to get started.

- **Live conditions** — big current temperature, condition (icon + text,
  day/night), feels-like, humidity, wind speed, UV index, pressure,
  sunrise/sunset, and air quality (AQI).
- **Daily forecast** — a 5-day strip (today + 4 days) with condition icon and
  high/low temperatures.
- **Extra readout** — pick one for the last grid cell: dew point, cloud cover,
  visibility, wind gust, or precipitation.
- **Auto-refresh** — off, manual, or every 30 seconds to 24 hours, with a
  cooldown after failures.
- **Manual refresh** — the back button, the menu's "Update now", or any of the
  per-block refresh settings.
- **Units & layout** — °C/°F, 12/24-hour clock, km/h or mph wind, portrait or
  landscape, city search.

## Controls

| Button | Action |
|--------|--------|
| Back (short) | Refresh weather / close menu |
| Menu | Open the menu (Update now, Settings, About) |
| Up/Down + Confirm | Navigate lists and popups |
| Power (long press) | Sleep (the screen keeps the last weather frame) |
| Power (hold at wake) | Wake the device |

## Supported Devices

- Xteink X3 (ESP32-C3, 792×528)
- Xteink X4 (ESP32-C3, 800×480)

One universal binary auto-detects the device at boot.

## Installation

> **Important:** USB-locked devices (devices with USB data transfer disabled,
> SD-only updates) **cannot** install this firmware.

Install with esptool from the
[releases page](https://github.com/SkyWalker541/InkStorm-Solo/releases):

```bash
pip install esptool
esptool.py --chip esp32c3 --baud 921600 --before default_reset --after hard_reset \
  write_flash --flash_mode dio --flash_size 16MB \
  0x0 bootloader.bin \
  0x8000 partitions.bin \
  0x10000 firmware-inkstorm-v1.0.0.bin
```

The first boot asks you to join a WiFi network and pick a city — after that
the weather is always on.

## Building from source

```bash
git clone --recurse-submodules https://github.com/SkyWalker541/InkStorm-Solo.git
cd InkStorm-Solo
pio run -e inkstorm
```

The firmware image is produced at `.pio/build/inkstorm/firmware-inkstorm.bin`.
Development notes live in [docs/development](docs/development).

## Credits

- **[CrossInk](https://github.com/uxjulia/CrossInk)** by
  [uxjulia](https://github.com/uxjulia) — the e-reader firmware this project
  is built on.
- **[CrossPoint Reader](https://github.com/crosspoint-reader/crosspoint-reader)**
  by Alistair Shepherd — the project CrossInk is forked from.
- **[FreeInk SDK](https://github.com/Free-Ink/freeink-sdk)** — the hardware
  abstraction layer.
- **[diy-esp32-epub-reader](https://github.com/atomic14/diy-esp32-epub-reader)**
  by atomic14 — the project that inspired CrossPoint.
- **[Open-Meteo](https://open-meteo.com/)** — weather data for the InkStorm app.
- **[ESP-IDF](https://github.com/espressif/esp-idf)** by Espressif — the chip
  and firmware SDK.

## License

MIT — see [LICENSE](LICENSE).
