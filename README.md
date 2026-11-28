# Weather Live Galaxy remote ads

Package: `apps.channelsapp.rateweather.samsungapps.com`.
Integration build: **1.3.1 / version code 17**. Version 1.3.0 / code 16 does not
read this endpoint. Building code 17 does not mean it has been published.

Revision 5 enables Banner, Native, Interstitial and warm-return App Open using
this app's production units. The owner explicitly requested pre-upload activation
on 2026-11-28. This does not establish that code 17 is approved or live. Code 16
does not consume this file. Revision 4 was the all-OFF release-validation baseline.

Supported controls: banner, four native placements, interstitial and warm-return
App Open. Unit IDs must belong to this publisher. The manifest AdMob application
ID cannot be remotely replaced. Splash standard interstitial is deliberately
unsupported; use App Open for eligible returns instead. Rewarded is not wired.

The APK fetches this canonical HTTPS URL on launch and at most once per minute
while foregrounded. Cache TTL is one hour here (APK bounds: 60 seconds to 24
hours). Missing/invalid/expired config means ads OFF. Lower revisions and changed
content at an already accepted revision are rejected. Increment `revision` for
every edit, including rollback; never roll back the number.

Consent, Premium, purchase/paywall, lifecycle and freshness gates cannot be
overridden. No cold-start full-screen ad; warm App Open requires a 30-second
background interval and a ready cached ad within the return window. Full-screen
minimums: 60 seconds for interstitial, 600 seconds for App Open. Interstitial
frequency is never more than once per two eligible placement opportunities.
Debug builds use demo IDs only. A config change drops old cached ads; visible
banner/native ads are disposed when eligibility is lost.

This file does not control Samsung billing. The existing products remain
`weather_live_monthly`, `weather_live_yearly`, `weather_live_lifetime`.
No passwords, private keys or receipt tokens belong in this repository.

Configuration accepted by an APK is not evidence of real ad fill or a purchase.
