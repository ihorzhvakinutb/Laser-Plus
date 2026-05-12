# Laser+

Public portfolio/reference version of an ESP32-S3 + LVGL industrial HMI concept for elevator monitoring.

This repository intentionally does **not** contain the full production firmware, private WordPress integration, real device credentials, final UI assets, or deployment-ready business logic. It is a safe public overview of the architecture and selected reusable patterns.

## What This Shows

- ESP32/LVGL HMI architecture direction
- RS485 sensor integration concept
- TFmini-i laser distance monitoring concept
- XY-MD01 temperature/humidity sensor workflow
- WordPress REST integration pattern with placeholders
- Industrial UI planning and safety-oriented status model

## What Is Not Included

- Production firmware
- Real WiFi credentials
- Real API keys
- Real customer/site identifiers
- Final LVGL/SquareLine generated UI
- WordPress production snippets
- Calibration values from a real installation
- Ready-to-flash binaries

## Architecture

```text
ESP32-S3 HMI
├─ Display + LVGL port
├─ Touch controller
├─ RS485 sensor bus
│  ├─ TFmini-i laser distance sensor
│  └─ XY-MD01 temperature/humidity sensor
├─ Safety/status calculation layer
├─ UI presentation layer
└─ Optional REST telemetry publisher
```

## Public Files

- `docs/ARCHITECTURE.md` - high-level architecture notes
- `docs/PUBLICATION_POLICY.md` - what was excluded and why
- `examples/config.example.h` - safe placeholder configuration
- `examples/wordpress_payload.example.json` - sample telemetry payload format

## Repository Status

This public version is for portfolio and technical reference only. It is not a complete commercial product and cannot be used as a drop-in replacement for the private firmware.

## Ownership

Copyright (c) Ihor Zhvakin. All rights reserved.

Unless a separate license is added later, this repository is published for viewing and reference only. Commercial copying, resale, or redistribution of the final product design is not permitted.
