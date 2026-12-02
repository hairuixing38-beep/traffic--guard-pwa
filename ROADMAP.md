# Traffic Guard 2.0 Roadmap

Product direction: a free-first, privacy-first network utility for iPhone, with automatic traffic measurement, network diagnostics, and carefully vetted VPN options.

## Product principles

- Free core experience; clearly disclose any provider limits or optional paid services.
- Never describe estimates as device-wide measurements.
- Never claim background monitoring or VPN connectivity unless the platform actually provides it.
- Do not bundle unknown free VPN endpoints, resell credentials, or route user traffic through an unverified operator.
- Explain what data is measured, where it is processed, and what a VPN provider can observe.

## Phase 1 — Reliable PWA foundation

Status: initial PWA published for user testing.

- Manual Wi-Fi/mobile usage estimates and upload/download entries.
- Local browser storage, monthly budget, threshold checks while the app is open, and CSV export.
- Clear disclosure that iOS PWA cannot read system-wide Wi-Fi/cellular byte counters or run continuously after being closed.

Next improvements:
- Add a guided setup page explaining how to check cellular usage in iOS Settings and router-side Wi-Fi usage where supported.
- Add data source labels (manual, browser estimate, system) so estimates are never confused with verified counters.
- Add backup/import for local records before any storage migration.

## Phase 2 — Browser network diagnostics

Target: PWA, only where browser APIs and network conditions allow.

- User-initiated latency and download tests against a controlled, HTTPS test endpoint.
- Show test server, timestamp, test size, and whether results are approximate.
- Use the Network Information API only as an optional hint; support is inconsistent and it does not provide total usage counters.
- Avoid silently downloading large test files or running tests in the background.
- Upload testing must be explicit, size-limited, and opt-in.

A trustworthy speed test needs a controlled test endpoint and bandwidth budget. Do not use random third-party files as an undisclosed test backend.

## Phase 3 — Native iOS measurement feasibility

A native iOS app is required for capabilities beyond the PWA sandbox. Investigate platform-approved APIs and entitlements before promising features.

- Determine which per-app or VPN-tunnel byte counters are available to the app.
- Do not assume an ordinary iOS app can read all device-wide Wi-Fi and cellular traffic.
- If traffic is measured only while routed through the app's own VPN tunnel, label it as tunnel traffic, not all device traffic.
- Document background execution, battery, App Store review, entitlement, and privacy constraints.
- Keep measurement local by default.

## Phase 4 — Vetted VPN provider integrations

No VPN provider is integrated yet.

Provider onboarding checklist:
- Public, independently reviewable privacy policy and ownership information.
- Clear free-tier limits, supported countries, protocols, and server locations.
- No requirement to install unknown root certificates or unrelated configuration profiles.
- No logging/retention claims presented as fact without evidence.
- Security review, provider terms review, and a user-visible data-flow explanation.
- User consent before connecting; a visible disconnect control.
- Do not promise anonymity or guaranteed security.

On iOS, VPN connection management requires native Network Extension support and the appropriate Apple entitlement. A PWA cannot create or switch a system VPN tunnel.

## Phase 5 — Automatic provider selection

Only after multiple providers are legitimately integrated and tested:

- auto is the default selection strategy.
- Evaluate availability, latency, packet loss, throughput, provider limits, and user-selected region.
- Apply privacy/security eligibility as a hard filter before comparing speed.
- Explain why a provider was selected and when the last test ran.
- Ask before switching if a change may interrupt calls, downloads, or other active sessions.
- Provide manual provider selection and a one-tap disconnect/fallback.
- Never silently switch to an unknown or less-trusted provider merely because it is faster.

## Current implementation status

| Capability | Status |
|---|---|
| Manual traffic log and local totals | Implemented in PWA |
| Monthly budget and in-app threshold checks | Implemented in PWA |
| CSV export | Implemented in PWA |
| Device-wide automatic Wi-Fi/cellular counters on iOS | Not available to this PWA |
| Guaranteed background monitoring after app is closed | Not available to this PWA |
| Controlled speed-test backend | Not integrated |
| VPN provider integration | Not integrated |
| Native iOS VPN and automatic switching | Not implemented; requires native app and entitlement |

This roadmap is a development plan, not a claim that future capabilities are already available.
