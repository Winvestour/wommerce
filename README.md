<div align="center">
  <img src="assets/icon.png" width="96" alt="">
</div>

# Wommerce Desktop

The native desktop shell for [Wommerce](https://www.winvestour.com/wommerce) — Winvestour's AI-powered e-commerce store builder. Built with [Tauri v2](https://tauri.app): a small, native window (~2 MB) that opens the live Wommerce web app.

**Download the latest release:** see the [Releases](https://github.com/Winvestour/wommerce/releases) page for Windows and Linux builds.

<div align="center">

<a href="https://github.com/Winvestour/wommerce/releases/latest"><img src="https://img.shields.io/github/v/release/Winvestour/wommerce?style=for-the-badge&color=0072CE&label=latest" alt="Latest release"></a>
<a href="https://github.com/Winvestour/wommerce/releases"><img src="https://img.shields.io/github/downloads/Winvestour/wommerce/total?style=for-the-badge&color=0072CE" alt="Downloads"></a>
<img src="https://img.shields.io/badge/platforms-Windows_%C2%B7_Linux-0072CE?style=for-the-badge" alt="Windows · Linux">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0072CE?style=for-the-badge" alt="MIT license"></a>

<a href="https://github.com/Winvestour/wommerce/releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-.exe_%C2%B7_.msi-0072CE?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" height="36"></a>&nbsp;
<a href="https://github.com/Winvestour/wommerce/releases/latest"><img src="https://img.shields.io/badge/Download_for_Linux-.deb_%C2%B7_.rpm_%C2%B7_.AppImage-0072CE?style=for-the-badge&logo=linux&logoColor=white" alt="Download for Linux" height="36"></a>&nbsp;
<a href="https://play.google.com/store/apps/details?id=com.winvestour.commerce"><img src="https://img.shields.io/badge/Google_Play-Android-414141?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play" height="36"></a>

<a href="https://www.winvestour.com/wommerce"><b>Website</b></a> · <a href="https://www.winvestour.com/register"><b>Create a free account</b></a> · <a href="https://github.com/Winvestour"><b>All Winvestour apps</b></a>

<img src="assets/hero.webp" alt="" width="760">

<sub>Free online store with products, orders, shipping, POS and its own mobile app.</sub>

</div>


## What this is

This shell contains **no application logic** — it's a thin native window around `https://www.winvestour.com`. All of Wommerce's actual functionality (AI store builder, products, payments, shipping) lives on the web and is identical across platforms; this repo only ships the native wrapper (window chrome, tray behavior, auto-sizing) so Wommerce installs and feels like a real desktop app.

- Branded title bar (frameless window, blue, drag-to-move)
- Single-instance (opening a second time focuses the existing window)
- Window size/position remembered between launches
- No telemetry, no bundled secrets, no local data storage beyond what the browser session already does

## Highlights

| | | |
|---|---|---|
| 🆓 **E-commerce, free forever** | 🧾 **Transparent, low commission** | 📱 **Your iOS + Android app included** |
| 🌐 **Multilingual content with AI** | 💳 **Card payments ready, no bank deal** | 📦 **Stock, orders, accounting — one panel** |

## Screenshots

<div align="center">
<img src="assets/phone-1.webp" alt="Wommerce screenshot 1" width="190">&nbsp;
<img src="assets/phone-2.webp" alt="Wommerce screenshot 2" width="190">&nbsp;
<img src="assets/phone-3.webp" alt="Wommerce screenshot 3" width="190">&nbsp;
<img src="assets/phone-4.webp" alt="Wommerce screenshot 4" width="190">
<br><br>
<a href="https://www.winvestour.com/wommerce/screenshots">See all screenshots →</a>
</div>

## Building locally

Prerequisites: [Rust](https://rustup.rs) (stable, MSVC toolchain on Windows), [Node.js](https://nodejs.org) 20+, and platform build tools ([Tauri prerequisites](https://tauri.app/start/prerequisites/)).

```bash
npm install
npm run tauri build
```

Output installers land in `src-tauri/target/release/bundle/`.

## Supported platforms

| Platform | Format | Status |
|---|---|---|
| Windows 10/11 | `.exe` (NSIS), `.msi` | ✅ |
| Linux | `.deb`, `.rpm`, `.AppImage` | ✅ (built via CI) |
| macOS | — | Not planned |

## Frequently asked questions

<details><summary><b>How do I build an e-commerce website?</b></summary><br>
Create a free Wommerce account and follow the setup wizard: name your store, pick a ready-made template and add your products. No coding is required and your online store is live in minutes.
</details>

<details><summary><b>Can I really create a free online store?</b></summary><br>
Yes. The Wommerce Free plan is free forever — no trial period and no credit card required. Build your store, add products and start selling; upgrade later only if you want more features.
</details>

<details><summary><b>Does my online store come with a mobile app?</b></summary><br>
Yes. Every Wommerce store includes a mobile app your customers can shop from. You also manage orders from your own phone and can sell face to face with the built-in POS.
</details>

<details><summary><b>How many languages and countries can I sell in?</b></summary><br>
Your store can be published in 33 languages and sell to 61 countries. Currency, language and shipping options adapt to each visitor's country automatically — no separate setup for international sales.
</details>

<details><summary><b>What are the fees and commission?</b></summary><br>
The Free plan has no monthly fee; you only pay a low, transparent platform commission on completed sales. Paid plans lower that rate. Every price is published on our pricing page — no hidden fees.
</details>

<details><summary><b>Can I use my own domain name?</b></summary><br>
Yes. Connect a domain you already own, or buy a new one directly through Winvestour. Hosting and the SSL certificate are included, so you never need to rent a separate server.
</details>

More answers on the [Wommerce website](https://www.winvestour.com/wommerce) and the [Winvestour organization page](https://github.com/Winvestour).

## More from Winvestour

One free account gives you all Winvestour apps.

<table><tr>
<td align="center" width="25%"><a href="https://github.com/Winvestour/winvestour"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winvestour.png" width="48" alt=""><br><b>Winvestour</b></a><br><sub><a href="https://www.winvestour.com/winvestour">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/wocial"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wocial.png" width="48" alt=""><br><b>Wocial</b></a><br><sub><a href="https://www.winvestour.com/wocial">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/winfluencers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winfluencers.png" width="48" alt=""><br><b>Winfluencers</b></a><br><sub><a href="https://www.winvestour.com/winfluencers">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/wellers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wellers.png" width="48" alt=""><br><b>Wellers</b></a><br><sub><a href="https://www.winvestour.com/wellers">Website</a></sub></td>
</tr></table>

<div align="center">

### Wommerce is free. Start today.

Creating an account and using the app is free. You only pay for the paid services you actually use.

<a href="https://www.winvestour.com/register"><img src="https://img.shields.io/badge/Create_a_free_account-0072CE?style=for-the-badge" alt="Create a free account" height="36"></a>&nbsp;
<a href="https://github.com/Winvestour/wommerce/releases/latest"><img src="https://img.shields.io/badge/Download-0072CE?style=for-the-badge&logo=github&logoColor=white" alt="Download" height="36"></a>

[Website](https://www.winvestour.com) · [About](https://www.winvestour.com/about) · [Blog](https://www.winvestour.com/blog) · [Contact](https://www.winvestour.com/contact) · [Privacy](https://www.winvestour.com/privacy) · [Terms](https://www.winvestour.com/terms)

[X](https://x.com/winvestour) · [Instagram](https://instagram.com/winvestour) · [LinkedIn](https://www.linkedin.com/in/winvestour-llc-940a6641b/) · [YouTube](https://www.youtube.com/@Winvestour) · [info@winvestour.com](mailto:info@winvestour.com)

</div>

## License

MIT — see [LICENSE](LICENSE).
