# Traffic Guard iPhone Home Screen Widget Plan

## User-selected display
The user wants traffic information on the iPhone Home Screen as a widget.

## Important platform truth
A normal iOS Home Screen widget built with WidgetKit is not a continuously running process and cannot provide a live Mbps speedometer. Apple schedules widget timeline refreshes and controls their frequency. Apple's current guidance says a frequently viewed widget commonly receives roughly 40–70 refreshes per 24 hours (about every 15–60 minutes), with variation and no guarantee. The widget should show the last recorded totals and the timestamp/source of the last update, not pretend to show live traffic speed.

## Implementation architecture
- Keep the current GitHub Pages PWA as the web dashboard and manual ledger.
- Add a native iOS app target plus a WidgetKit extension for a real Home Screen widget.
- Share compact, privacy-preserving counters between the containing app and widget using an App Group shared container.
- Widget sizes:
  - Small: today's total + last updated time.
  - Medium: Wi-Fi and cellular totals separately, plus VPN usage status/total when available.
  - Large: today's and monthly totals, upload/download split, source/coverage labels.
- Use WidgetKit timelines and reload requests only when the native app or Network Extension has new validated data. Respect the system refresh budget.
- If the VPN Packet Tunnel Provider supplies counters, label them explicitly as VPN-routed bytes. Do not add them to device-wide estimates unless overlap is understood and removed.
- If ordinary non-VPN system-wide counters are unavailable, show "not available" or a clearly labelled estimate; never fabricate a live counter.

## Optional future enhancement
A Live Activity could offer more frequent ongoing status during an explicitly started session, subject to ActivityKit rules and system update limits. It is not a substitute for an always-live Home Screen widget and should be evaluated separately.

## Development prerequisites and validation
- WidgetKit and a Home Screen widget require a native iOS app/extension; a Safari PWA alone cannot install a custom iOS Home Screen widget.
- Build and sign with Xcode on macOS (or a suitable managed/cloud Mac build environment), test on a real iPhone, and verify required Apple Developer capabilities.
- Validate data sharing, widget refresh behavior, battery impact, VPN on/off transitions, and stale-data labels before release.
