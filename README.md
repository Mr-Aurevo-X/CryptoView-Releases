# CryptoView — Mr-Aurevo-X

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)](LICENSE)

A local crypto reader for Windows: cross-checked news, prices in euros (table or bubbles), coin sheets, market research and the Fear & Greed index. Void Glow theme, French and English interface.

**Windows 10 / 11 · 64-bit** · PolyForm Noncommercial 1.0.0 · **unsigned** installer (SmartScreen may warn).

Release: [Latest](https://github.com/Mr-Aurevo-X/CryptoView-Releases/releases/latest) → `CryptoView_<version>_x64-setup.exe`  
Source: private repository (development only). This repository only hosts the installers and the legal texts.

---

![CryptoView](docs/screenshots/ui.png)

## What it does

- **Journal** — public crypto news feeds, grouped and cross-checked across outlets, in four desks: Markets, Bitcoin, Ethereum & altcoins, Regulation. Sponsored posts, presales, buying guides and “price predictions” are filtered out. Excerpts are quoted as published, never rewritten.
- **Prices** — top 100 coins by market cap from CoinGecko, in EUR: 1h / 24h / 7d moves, market cap, volume, 7-day sparkline, favourites. Two views: a **table**, or **bubbles** sized by price change or market cap (green up, red down; click a bubble to open its sheet).
- **Coin sheets** — price chart (24h to 1 year), key figures, description, official links, related news. **Strong points** and **points to watch** are computed from the public figures only (rank, age, capped supply, liquidity, pending unlocks, distance to all-time high) — no opinion added.
- **Pros** — the Fear & Greed index over 30 days, and market research published by Coin Metrics, Ecoinometrics, CoinShares Research, ARK Invest, Arthur Hayes and Lyn Alden, with a link to each original.

Follows, favourites and settings stay on your computer. No account, no wallet, no exchange login, no telemetry.

## Install

1. Download `CryptoView_<version>_x64-setup.exe` from [Releases](https://github.com/Mr-Aurevo-X/CryptoView-Releases/releases/latest).
2. Run it and follow the installer, then start **CryptoView** from the Start menu.
3. To update, run the newer installer over the existing install.

If SmartScreen shows “Windows protected your PC”: *More info* → *Run anyway*. The binaries are not Authenticode-signed; this is a reputation warning, not an antivirus verdict.

### Requirements

- **WebView2 Runtime** — already present on an up-to-date Windows 10 / 11. Otherwise the installer fetches it, or:

```powershell
winget install -e --id Microsoft.EdgeWebView2Runtime
```

- An **Internet connection** (news feeds, CoinGecko prices, Fear & Greed index).

## Updates

At launch, CryptoView reads the latest release of this repository on `api.github.com` (read-only). If it is newer, a banner offers a link to the release page. Nothing is downloaded or installed automatically. The check can be turned off in *Settings › Updates*; the setting is shared with the other Mr-Aurevo-X apps.

## Network

Public news feeds, `api.coingecko.com` and `coin-images.coingecko.com` (prices, sheets, logos), `api.alternative.me` (Fear & Greed), `api.mymemory.translated.net` (only when a title or excerpt is translated), `api.github.com` (release check). Details in [PRIVACY.md](PRIVACY.md).

## Not investment advice

CryptoView is a reading tool. It gives no investment advice, no buy or sell recommendation and no price prediction, and it is not a crypto-asset service provider. Research in the Pros tab is the opinion of its authors. Crypto-assets are highly volatile: you can lose all or part of your capital.

## License

CryptoView is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE): free for personal, non-commercial use. Copyright (c) 2026 Mr-Aurevo-X. All rights reserved.

- [LICENSE](LICENSE) — full license text (French summary: [LICENSE.fr.md](LICENSE.fr.md))
- [NOTICE](NOTICE) — required notice and third-party credits
- [TRADEMARK.md](TRADEMARK.md) — names and marks
- [TERMS.md](TERMS.md) — terms of use · [PRIVACY.md](PRIVACY.md) — privacy · [SECURITY.md](SECURITY.md) — security policy

Titles, excerpts, logos and project names belong to their authors. Market data: CoinGecko. Fear & Greed index: alternative.me.

Read-only distribution: no pull requests, no issues, no external contributions.
