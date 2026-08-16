# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-08-16

Initial release of the standalone firmware.

InkStorm Solo — the InkStorm weather app as the only firmware on the device.
Derived from the InkStorm dual-boot v1.0.0 weather partition (built on
CrossInk v1.5.0), with the dual-boot machinery removed.

- **Solo weather firmware** — boots straight into the weather app; no reader,
  bookshelf, or settings menu in the image.
- **Weather app** — current conditions, a 5-day forecast strip, air quality,
  and per-block refresh intervals, powered by Open-Meteo (no API key, enter a
  city or ZIP code).
- **Always on** — the device stays awake indefinitely; there is no inactivity
  auto-sleep.
- **CrossInk-style sleep** — a long press of the power button puts the device
  to sleep (the e-ink panel keeps the last weather frame); press and hold to
  wake. The power-button tap/hold option rows were removed from weather
  settings, and the "Launch CrossInk" menu item is gone.
- **Universal firmware** — one binary auto-detects Xteink X3/X4 at boot.

Upstream: built on CrossInk v1.5.0 (by uxjulia) and CrossPoint Reader (by
Alistair Shepherd).
