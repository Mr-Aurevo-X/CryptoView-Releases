# Privacy Policy / GDPR — CryptoView / Mr-Aurevo-X Suite

Publisher: Mr-Aurevo-X · Product: CryptoView  
Copyright (c) 2026 Mr-Aurevo-X. All rights reserved.

## 1. Publisher collection: none

Mr-Aurevo-X does **not** collect personal data on its servers. There is **no** analytics tracker, **no** crash-reporting telemetry, **no** user account, **no** wallet and **no** exchange login.

Because the publisher does not gather, process, store, or transmit personal data to any Mr-Aurevo-X server, GDPR rights that assume a publisher-side filing (access / erasure on our servers) do not apply. You may uninstall the software and delete local data at any time.

## 2. Architecture: local-first

CryptoView runs on your machine (Tauri + WebView2). Follows, favourites, read stories and the theme live in the window's `localStorage`. Feed, price and translation caches live in `%APPDATA%\be.cryptoview.desktop`. The shared update-check setting lives in `%LOCALAPPDATA%\Mr-Aurevo-X\user-settings.json`.

## 3. Network calls (not publisher telemetry)

CryptoView is a news and price reader: it needs the network. Each call is a plain public request; none carries an identifier of yours.

| Component | Why | With whom |
|-----------|-----|-----------|
| Journal and Pros feeds | Read public RSS / Atom feeds | The outlets listed in Settings › Source health |
| Prices, coin sheets, charts | Public market data in EUR | `api.coingecko.com` |
| Coin logos | Images shown in the lists | `coin-images.coingecko.com` |
| Fear & Greed index | Market sentiment | `api.alternative.me` |
| Translation | A title or excerpt in another language — **that text leaves this PC** | `api.mymemory.translated.net` |
| Release notice | Compare the local version with the latest GitHub release (no download) — can be turned off in Settings | `api.github.com` |
| Links you click | Open an article or a release page in your browser | That site and its privacy policy |

## 4. Contact

GitHub organization: https://github.com/Mr-Aurevo-X
