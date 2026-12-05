# GPS Speedometer

A mobile-first GPS speedometer PWA with an OLED-inspired cockpit interface. It runs entirely in the browser, with live speed, trip statistics, overspeed alerts, HUD mode, and an optional demo/simulation mode.

**Live app:** https://speed.idunz.my.id

## Features

- Real-time GPS speed using the browser Geolocation API
- KM/h and MPH unit switching
- Adjustable configurable speed limit
- Overspeed visual and audio alarms
- Live 30-second speed sparkline
- Top speed, moving average speed, trip distance, and active duration
- All-time maximum speed saved in local storage
- GPS accuracy and battery status indicators
- Screen Wake Lock support while tracking
- HUD mode with mirrored display for windscreen use
- Demo/simulation mode for testing without movement
- Portrait and landscape layouts with mobile safe-area support
- PWA manifest for installation as a standalone app

## Requirements

- A modern browser with Geolocation API support
- HTTPS for real GPS tracking (localhost is also supported for local development)
- Location permission granted by the browser
- An open area or GPS-enabled device for accurate readings

> GPS availability and accuracy depend on the device, browser, and environment. Speed values should not be used as a replacement for an automotive speedometer or navigation device.

## Getting Started

This project has no build step or package dependencies. It consists of a static HTML app and a PWA manifest.

### Run locally

Using Python:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

Or use any static file server, for example:

```bash
npx serve .
```

Geolocation works on localhost, but a real HTTPS deployment is required for other network origins.

## Usage

1. Open the app and allow location access.
2. Press **Start** to begin tracking.
3. Switch between **KM/H** and **MPH** as needed.
4. Use the **+** and **−** controls to change the speed limit.
5. Press **HUD Mode** to mirror the dashboard for windscreen use.
6. Use **Demo / Simulasi** to preview the dashboard without GPS movement.
7. Press **Reset** twice within 2.5 seconds to reset trip statistics.

The app pauses GPS tracking and releases Wake Lock when **Pause** is selected or the tracking session stops.

## Project Files

- `index.html` — App structure, styles, dashboard logic, GPS processing, telemetry, and PWA UI
- `manifest.json` — PWA metadata and installation configuration
- `icon-512.png` — 512 px application icon
- `CNAME` — Custom domain configuration for GitHub Pages

## Deployment

The repository is suitable for any static host, including GitHub Pages. HTTPS is strongly recommended because browser geolocation requires a secure context.

The configured custom domain is:

```text
speed.idunz.my.id
```

## Browser Support

The core dashboard works in modern desktop and mobile browsers. Feature availability may vary:

- Geolocation: `navigator.geolocation`
- Screen Wake Lock: `navigator.wakeLock`
- Battery status: `navigator.getBattery()`
- Web Audio API

These optional APIs fail gracefully where unsupported.

## License

No license has been specified for this repository. All rights reserved unless a license is added.
