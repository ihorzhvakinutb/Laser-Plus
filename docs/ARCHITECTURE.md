# Laser+ Architecture Notes

Laser+ is built around a simple separation of responsibilities:

- Hardware port layer: display, touch, I2C, RGB LCD, and LVGL tick/flush integration.
- Sensor layer: RS485/Modbus communication and sensor-specific decoding.
- State layer: filtered measurements, alarm thresholds, online/offline detection, and status mapping.
- UI layer: LVGL labels, bars, status colors, and readable industrial screens.
- Telemetry layer: optional REST publishing with a replaceable backend.

## Public Design Principles

- No blocking UI loops.
- Keep sensor reads on predictable intervals.
- Keep status calculation separate from rendering.
- Treat communication failures as first-class states.
- Use placeholders for every secret or site-specific value.
- Keep future multi-device support in mind.

## Private Production Details Not Published

The private project contains real integration details, exact UI implementation, deployment-specific thresholds, and customer/site configuration. Those details are intentionally excluded from the public package.
