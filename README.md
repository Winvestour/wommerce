<p align="center"><img src="assets/banner.png" alt="Wommerce: your online store, with its own app." width="100%"></p>

<p align="center"><a href="https://github.com/Winvestour/wommerce/releases/latest"><b>Download for Windows or Linux</b></a> &nbsp;·&nbsp; <a href="https://play.google.com/store/apps/details?id=com.winvestour.commerce"><b>Google Play</b></a> &nbsp;·&nbsp; <a href="https://www.winvestour.com/wommerce"><b>Open in the browser</b></a></p>

# Wommerce

Wommerce builds and runs your online store. You set it up with a wizard, add your products and start taking card payments online and in your shop. Your customers get a storefront in their language and a mobile app; you manage orders from your phone or your computer.

<img src="assets/how-it-works.png" alt="How Wommerce works: 1. Name your store; 2. Add your products; 3. Take payments; 4. Sell further" width="100%">

## A store built with Wommerce

[ACME Fast Food](https://acme-fast-food.winvestour.com/en) is a demo restaurant store made with Wommerce Restaurant. These are its pages as a customer sees them; you can open the store and try it.

<a href="https://acme-fast-food.winvestour.com/en"><img src="assets/store-home.webp" alt="ACME Fast Food storefront home page, built with Wommerce" width="100%"></a>

<a href="https://acme-fast-food.winvestour.com/en"><img src="assets/store-menu.webp" alt="ACME Fast Food menu with categories and products, built with Wommerce" width="100%"></a>

## What you get

- **Store builder** with unlimited products, variants and stock tracking.
- **Built-in POS** for card payments in your shop, with no bank agreement or application.
- **A mobile app for your store** on iOS and Android in every plan. Publishing it to the app stores is not included.
- **Up to 33 storefront languages**, depending on your plan, and sales to 61 countries.
- **Your own address:** a free name.winvestour.com subdomain, or your own domain with hosting and SSL included.
- **Customer accounts, loyalty points, delivery zones and staff roles** in the same panel.

## Pricing

Every Wommerce plan starts with a 7-day free trial. A card is needed to start, but you are not charged during the trial. Each plan has a monthly price plus a low platform commission on completed sales; on the Pro plan you can take commission-free payments through your own Stripe account. All prices are on the [Wommerce page](https://www.winvestour.com/wommerce).

## Download

| Platform | How to get it |
|---|---|
| Windows 10/11 | `.exe` or `.msi` from the [latest release](https://github.com/Winvestour/wommerce/releases/latest) |
| Linux | `.deb`, `.rpm` or `.AppImage` from the [latest release](https://github.com/Winvestour/wommerce/releases/latest) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.winvestour.commerce), or the [direct APK](https://www.winvestour.com/downloads/Wommerce.apk) for devices without Play Store |
| Any browser | [winvestour.com/wommerce](https://www.winvestour.com/wommerce), same account and data |

The Windows installer is not code-signed yet, so Windows may show an "unknown publisher" prompt. It is built in the open from this repository by GitHub Actions, so you can check exactly what you install.

## Questions

<details><summary><b>Do I need to know how to code?</b></summary><br>
No. The setup wizard asks for your store name, and your store arrives set up with a ready theme, a sample category and sample products. Replace them with your own and your store is live in minutes.
</details>

<details><summary><b>Does my store come with a mobile app?</b></summary><br>
Yes. Every plan includes a mobile app your customers can shop from, and you can manage orders from your own phone. Publishing the app to the stores is not included.
</details>

<details><summary><b>Can I use my own domain?</b></summary><br>
Yes. Connect a domain you already own or buy one through Winvestour. Hosting and the SSL certificate are included.
</details>

More answers on the [Wommerce page](https://www.winvestour.com/wommerce).

## About this repository

This is the native desktop app for Wommerce: a small [Tauri v2](https://tauri.app) window, about 2 MB, that opens the live Wommerce web app. Everything Wommerce does (the store builder, products, payments and shipping) runs on the web and is the same on every platform. This repository only holds the native wrapper:

- a branded, frameless blue title bar
- a single instance: opening it again focuses the open window
- window size and position remembered between launches
- no application logic, no telemetry, no bundled secrets

To build it yourself you need [Rust](https://rustup.rs), [Node.js](https://nodejs.org) 20+ and the [Tauri prerequisites](https://tauri.app/start/prerequisites/):

```bash
npm install
npm run tauri build
```

Installers land in `src-tauri/target/release/bundle/`. macOS builds are not planned.

## More from Winvestour

One Winvestour account works across all four apps.

<table><tr>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wocial"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wocial.png" width="48" alt=""><br><b>Wocial</b></a><br><sub>Social media</sub></td>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/winfluencers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winfluencers.png" width="48" alt=""><br><b>Winfluencers</b></a><br><sub>Influencer program</sub></td>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wellers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wellers.png" width="48" alt=""><br><b>Wellers</b></a><br><sub>Reseller program</sub></td>
</tr></table>

<p align="center"><sub>Made by <a href="https://www.winvestour.com">Winvestour LLC</a>. Keep buzzing.</sub><br><sub><a href="https://www.winvestour.com">Website</a> · <a href="https://www.winvestour.com/contact">Contact</a> · <a href="https://www.winvestour.com/privacy">Privacy</a> · <a href="https://www.winvestour.com/terms">Terms</a> · <a href="https://x.com/winvestour">X</a> · <a href="https://instagram.com/winvestour">Instagram</a> · <a href="https://www.tiktok.com/@winvestour">TikTok</a> · <a href="https://www.youtube.com/@Winvestour">YouTube</a></sub></p>

## Licence

MIT, see [LICENSE](LICENSE).
