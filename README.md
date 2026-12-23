# Monport Sender (Web)

A single-page, free GRBL G-code sender that runs entirely in the browser
using the [Web Serial API](https://developer.chrome.com/docs/capabilities/serial) —
no app install, no build pipeline, no OTG driver hassle.

**Requires Chrome or Edge** (desktop, or Chrome on Android — update Chrome
from the Play Store if the Connect button says it's unsupported). Firefox
and Safari don't support Web Serial.

## Use it

- **From a laptop** (Windows/Mac/Linux): plug the laser in with a normal
  USB cable, open this page in Chrome, click Connect, pick the laser's
  port from the browser's popup. No OTG adapter needed at all.
- **From an Android tablet/phone**: needs a USB-OTG cable/adapter between
  the device and the laser, same as any other option — Web Serial doesn't
  remove that hardware requirement, only the need for a separate app.

Same requirement as before: the laser's controller must be **GRBL**
(speaks plain text G-code over USB serial), not **Ruida** (its own
keypad/screen, closed protocol).

Generate the G-code itself with something free — [LaserGRBL](https://lasergrbl.com/)
(Windows) or [LaserWeb4](https://github.com/LaserWeb/LaserWeb4)
(cross-platform) — then load that file here to run it.
