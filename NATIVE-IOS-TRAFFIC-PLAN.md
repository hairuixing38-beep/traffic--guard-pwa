# Native iOS traffic monitoring implementation plan

## Product goal
Provide two clearly separated measurement modes:
1. Best-effort ordinary network usage when VPN is off.
2. Packet/byte accounting for traffic routed through Traffic Guard's VPN tunnel when VPN is on.

Never label estimates as exact device-wide totals. Never add VPN tunnel counters to ordinary interface totals without explicit deduplication and a documented measurement boundary.

## iOS platform constraints
- A Safari/PWA cannot read system-wide Wi-Fi or cellular byte counters and cannot run continuous background monitoring after it is closed.
- A native iOS app may use Network Extension only for supported extension types and approved entitlements.
- A Packet Tunnel Provider can inspect packets delivered to its virtual interface and account inbound/outbound bytes for traffic routed through that tunnel.
- A full-tunnel configuration (for example includeAllNetworks) still has system-defined exclusions. It is not a guarantee that every byte on the device is visible.
- Network Extension capabilities require the appropriate App ID entitlement and an app extension target; approval and distribution requirements must be validated before promising production VPN support.

## Proposed architecture

### A. VPN-off / ordinary network mode
- Do not claim access to a universal system-wide counter.
- Investigate only supported, privacy-preserving sources available to a native iOS app.
- If no supported system counter exists, label values as unavailable or best-effort estimates; offer optional manual reconciliation against iOS Settings > Cellular and carrier usage.
- Do not silently install profiles, capture unrelated traffic, or collect browsing contents.

### B. VPN-on mode
- Native app + Packet Tunnel Provider extension.
- Count bytes at the tunnel boundary in both directions.
- Persist cumulative counters locally and periodically checkpoint them so app UI termination does not erase extension accounting.
- Track session start/end, network path type where reliably available, reconnects, and counter reset boundaries.
- Clearly label this as VPN-routed traffic, not the device's complete network usage.
- Exclude tunnel transport overhead or report it separately if it can be measured reliably.
- Avoid logging packet payloads, destination histories, DNS queries, or credentials.

### C. Unified dashboard
- Separate tiles: ordinary Wi-Fi, ordinary cellular, VPN upload, VPN download.
- Display source and confidence/coverage label for every figure.
- Never sum overlapping figures into a single total unless overlap has been proven absent.
- Daily/monthly aggregation and local-only storage by default.
- Export CSV and provide a resettable accounting period.

## Development gates
1. Confirm Apple Developer account, Xcode/macOS access, bundle identifiers, and Network Extension entitlement availability.
2. Build a minimal native app and Packet Tunnel Provider prototype using Apple's supported sample/API patterns.
3. Verify tunnel byte counters across Wi-Fi-to-cellular transitions, reconnects, sleep/wake, and app termination.
4. Separately investigate whether any supported non-VPN device-wide counters are available; if not, expose the limitation honestly.
5. Only after prototype validation integrate a vetted VPN protocol/provider. Do not ship unknown free relays or hard-code untrusted credentials.

## Current repository status
The existing GitHub Pages PWA remains a manual traffic ledger and web latency checker. It is not a native VPN client and does not perform device-wide background traffic monitoring.
