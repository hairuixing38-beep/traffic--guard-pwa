# Traffic Guard

A lightweight, privacy-first traffic estimation PWA.

## Current scope
- Estimate and record Wi-Fi and mobile-data usage separately.
- Track upload and download estimates.
- Monthly usage totals and configurable budget reminders.
- Local-only storage and CSV export.
- Offline-capable PWA shell.

## Important iOS limitation
An iOS Safari PWA cannot read the device-wide cellular/Wi-Fi traffic counters, and iOS does not guarantee continuous background execution after the app is closed. Therefore, this app provides user-entered and in-app estimates; it does not claim to be a system-level background traffic monitor.

## VPN integration
Automatic VPN provider switching, provider speed tests, and free VPN service integration require separately vetted providers and, on iOS, native Network Extension capabilities and entitlements. They are not represented as working features in this PWA.

## Run locally
Serve this directory over HTTPS (or localhost) and open it in Safari. Use Share -> Add to Home Screen to install.


## Development plan

See [ROADMAP.md](ROADMAP.md) for the phased plan for browser diagnostics, native iOS traffic measurement, vetted VPN integrations, and automatic provider selection.
