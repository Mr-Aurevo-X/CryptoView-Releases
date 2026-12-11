# CryptoView

[![CryptoView version](https://img.shields.io/github/v/release/Mr-Aurevo-X/CryptoView-Releases?style=flat-square&label=&color=e53935)](https://github.com/Mr-Aurevo-X/CryptoView-Releases/releases/latest)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![Platform: Windows 10/11 x64](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-555?style=flat-square)](#download)

A local crypto journal for Windows: news, prices, coin pages and market analyses, read straight from public sources. No price prediction, no investment advice.

This repository hosts the official installers. The source code is in [ViewKit](https://github.com/Mr-Aurevo-X/ViewKit) (`apps/cryptoview`).

![CryptoView](docs/screenshots/ui.png)

## Features

A local crypto journal: news, prices, coin pages and market analyses. No price prediction, no investment advice.

- **Journal**: grouped and cross-checked news in four desks: Markets, Bitcoin, Ethereum & altcoins, Regulation. Sponsored content, presales, buying guides and "price predictions" are filtered out.
- **Prices**: the top 100 coins by market cap, in euros (CoinGecko), as a table or as bubbles. Favourites, total market cap and BTC · ETH dominance. Refreshed every two minutes.
- **Coins**: one coin in detail: charts, key figures, description, official links, and the journal stories that mention it. Its *landmarks* and *points of caution* each apply a fixed, displayed rule to the coin's figures, with no added opinion.
- **Pros**: the Fear & Greed index (alternative.me) over 30 days, then market analyses from named authors, each with its point of view stated.
- **More**: Week, Actors, Following, Glossary, Charter, Settings (source health, up to 20 personal RSS or Atom feeds).

CryptoView is a reading tool, not investment advice nor a crypto-asset service provider. Crypto-assets are highly volatile: you can lose all or part of your capital.

## Download

1. Download `CryptoView_<version>_x64-setup.exe` from the [latest release](https://github.com/Mr-Aurevo-X/CryptoView-Releases/releases/latest).
2. Check its SHA-256 against the one given in the release note:

   ```powershell
   Get-FileHash .\CryptoView_0.4.0_x64-setup.exe -Algorithm SHA256
   ```

3. Run it, then start **CryptoView** from the Start menu. To update, run the newer installer over the existing install.

Windows 10 or 11, x64, with the WebView2 Runtime (already present on an up-to-date Windows; otherwise `winget install -e --id Microsoft.EdgeWebView2Runtime`). The installer is not Authenticode-signed: if SmartScreen shows "Windows protected your PC", choose *More info* → *Run anyway*. That is a reputation warning, not an antivirus verdict.

**Updates.** CryptoView reads the latest release of this repository through the GitHub API. If it is newer, a banner links to the release page. Nothing is downloaded or installed automatically; the check can be turned off in Settings.

## Privacy

No account, no telemetry, no Mr-Aurevo-X server. Every request goes straight from your computer to a public feed or data provider, which sees your IP address. [PRIVACY.md](PRIVACY.md) lists every host the app contacts, what stays on your computer and how to delete it all.

## Build from source

See the [ViewKit README](https://github.com/Mr-Aurevo-X/ViewKit#build-from-source): `npm install`, `npm run check`, then `npm run installer` in `apps/cryptoview`.

## Security / Contributing

Issues are welcome (bugs, ideas). Pull requests are not accepted. Security issues: see [SECURITY.md](SECURITY.md) (private reporting). Please open issues in [ViewKit](https://github.com/Mr-Aurevo-X/ViewKit/issues) ([CONTRIBUTING.md](CONTRIBUTING.md)).

## License

Copyright (C) 2026 Mr-Aurevo-X. CryptoView is free software under the [GNU General Public License v3.0 or later](LICENSE), provided as is, without warranty of any kind. See [NOTICE](NOTICE), [TERMS.md](TERMS.md), [TRADEMARK.md](TRADEMARK.md) (names and logos are not covered by the GPL) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). An unofficial French note is in [LICENSE.fr.md](LICENSE.fr.md).

Versions 0.3.1 and earlier were released under the PolyForm Noncommercial License 1.0.0 and remain under that license.

---

[mr-aurevo-x.github.io](https://mr-aurevo-x.github.io)
