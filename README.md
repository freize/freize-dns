<div align="center">

# 🛡️ FreizeDNS — Official Website

**Landing page and release hub for FreizeDNS — a secure, customizable DNS-over-HTTPS client for Android & Android TV.**

[![Website](https://img.shields.io/badge/Website-app.freize.net-06b6d4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://app.freize.net)
[![Latest Release](https://img.shields.io/github/v/release/freize/freize-dns?style=for-the-badge&color=0284c7&label=Release)](https://github.com/freize/freize-dns/releases/latest)
[![Platform](https://img.shields.io/badge/Android-6.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Android TV](https://img.shields.io/badge/Android%20TV%20%2F%20Google%20TV-Supported-3b82f6?style=for-the-badge&logo=android&logoColor=white)](#)
[![Root](https://img.shields.io/badge/Root-Not%20Required-8b5cf6?style=for-the-badge)](#)

</div>

---

## ✨ About FreizeDNS

FreizeDNS is a lightweight, native DNS client designed for Android smartphones, tablets, and Android TV / Google TV devices.

- **Encrypted DNS-over-HTTPS (DoH):** Protects DNS queries from ISP tracking and tampering.
- **Android TV & Wide-Screen Ready:** Adaptive interface built for large displays and remote control navigation.
- **Built-in Firewall & App Exclusions:** Control network access per app without root privileges.
- **IPv6 Support & Leak Protection:** Native IPv6 support with optional IPv6 blocking.
- **Trusted Wi-Fi:** Automatically pauses filtering on trusted home networks.
- **Local DNS Lists & Freize ID:** Real-time local list processing and personalized server settings.
- **Bilingual UI:** Full English and Russian localization.

---

## 🌐 Website Features

- **Zero-Build Static Architecture:** Single `index.html` powered by Tailwind CSS (CDN) and vanilla JavaScript, hosted on GitHub Pages (`app.freize.net`).
- **Auto Language Detection (EN / RU):** Detects browser language automatically with persistent `localStorage` switching.
- **Dynamic Version & Changelog:** Pulls the latest release version, localized changelog, and download base URL directly from `/update-ng.json`, enriched with release date and APK file sizes via the GitHub Releases API.
- **Smart APK Architecture Detection:** Uses User-Agent Client Hints and Android heuristics to detect the visitor's device, provide a direct download link, and highlight the best-matching APK (`ARM64`, `ARM32`, `x86_64`, `x86`, or `Universal`).
- **Screenshot Gallery & Lightbox:** Responsive horizontal album loaded from `/screenshot/list.json` with keyboard navigation, touch swipe support, and full-screen preview.

---

## 📦 Downloads & Releases

All APK builds (`universal`, `arm64-v8a`, `armeabi-v7a`, `x86_64`, and `x86`) are published and served via [GitHub Releases](https://github.com/freize/freize-dns/releases).

---

## 📁 Repository Structure

```text
freize-dns/
├── CNAME                   # Custom domain config (app.freize.net)
├── README.md               # Repository documentation
├── index.html              # Main landing page
├── update-ng.json          # App release metadata, localized changelogs & release APK URL
├── strategy.json           # Remote service configuration
├── img/                    # Brand assets & background
│   ├── logo.svg
│   └── background.jpg
└── screenshot/             # App screenshots for the gallery
    ├── list.json           # Image manifest for GitHub Pages
    └── 1.png ... 11.png    # Gallery screenshots
```
