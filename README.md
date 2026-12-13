<div align="center">

# 🔧 Automated Android Build Pipeline

[![Daily Build](https://img.shields.io/github/actions/workflow/status/RookieEnough/Morphe-AutoBuilds/patch.yml?label=Daily%20Build&style=for-the-badge&color=2ea44f)](https://github.com/RookieEnough/Morphe-AutoBuilds/actions/workflows/patch.yml)
[![Python Version](https://img.shields.io/badge/Python-3.11%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/github/license/RookieEnough/Revanced-AutoBuilds?style=for-the-badge&color=orange)](LICENSE)


<p align="center">
  <a href="https://ko-fi.com/rookie_z" target="_blank"><img src="https://storage.ko-fi.com/cdn/kofi6.png?v=6" height="30" style="height:30px; border-radius:8px; display:inline-block;" alt="Donate via Ko-fi" /></a>
  &nbsp;&nbsp;
  <a href="https://buymeachai.ezee.li/RookieZ" target="_blank"><img src="https://raw.githubusercontent.com/TakiShiwa/donate-with-upi/ffbb38749891aeb62e758a3692698e346e3df2da/Button/SVG/UPI-light-blue-01.svg" height="30" style="height:30px; border-radius:8px; display:inline-block;" alt="Donate via UPI" /></a>
  <br />
  <a href="https://paypal.me/RookieEnough" target="_blank"><img src="https://raw.githubusercontent.com/stefan-niedermann/paypal-donate-button/master/paypal-donate-button.png" height="50" style="height:50px; border-radius:8px; display:inline-block; margin-top:8px;" alt="Donate via PayPal" /></a>
</p>



<p align="center">
  <strong>Config-driven CI builds for Android</strong><br>
  Multi-source • Multi-architecture • GitHub Actions Powered
</p>

<p align="center">
A sophisticated, automated pipeline that assembles installable Android applications for <strong>non-rooted devices</strong>. The system fetches build tooling, downloads base APKs from multiple sources, applies community build configurations, and produces architecture-specific outputs.
</p>

[![Report Bug](https://img.shields.io/badge/Report%20Bug-0A0A0A?style=flat&logo=github&logoColor=white)](https://github.com/RookieEnough/Morphe-AutoBuilds/issues)
[![Request Feature](https://img.shields.io/badge/Request%20Feature-0A0A0A?style=flat&logo=github&logoColor=white)](https://github.com/RookieEnough/Morphe-AutoBuilds/issues)


</div>

---

## ⚡ At a Glance

> **Note:** This repository hosts **no downloadable files**. Builds are produced automatically every day at 06:00 UTC for personal use. See the [Disclaimer](#️-disclaimer--legal) below.

### 📱 Supported Apps & Architectures

The full list of supported apps lives in [`patch-config.json`](patch-config.json) (100 apps and growing). Each app can target `arm64-v8a`, `armeabi-v7a`, and/or `universal` builds, configured in [`arch-config.json`](arch-config.json).

*( Legend: ✅ = Available / ❌ = Not configured )*

### 📲 Obtainium Import URLs

Click any **Import** link below on Android with [Obtainium](https://github.com/ImranR98/Obtainium) installed to add that app directly. Each link uses a version-agnostic `apkFilterRegEx` so future releases are matched automatically.

<details>
<summary>Show Obtainium import links (97 packages)</summary>

| App | Architecture | Patch Source | APK Filter Regex | Obtainium |
| --- | --- | --- | --- | --- |
| Aiocal | `universal` | `morphe-patches` | `^aiocal-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.morphe.autobuilds.aiocal%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Aiocal%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eaiocal-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Alarmo | `universal` | `paresh` | `^alarmo-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.bytesong.missionalarm%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Alarmo%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ealarmo-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Avocards | `universal` | `morphe-patches` | `^avocards-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.avocards%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Avocards%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eavocards-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Bussu | `universal` | `morphe-patches` | `^bussu-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.busuu.android.enc%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Bussu%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ebussu-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Cake | `universal` | `morphe-patches` | `^cake-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22me.mycake%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Cake%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ecake-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Calistree | `universal` | `morphe-patches` | `^calistree-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.calistree.calistree%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Calistree%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ecalistree-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Camscanner | `universal` | `morphe-patches` | `^camscanner-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.intsig.camscanner%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Camscanner%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ecamscanner-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Chargeprice | `universal` | `morphe-patches` | `^chargeprice-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22fr.chargeprice.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Chargeprice%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Echargeprice-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Crex | `universal` | `paresh` | `^crex-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22in.cricketexchange.app.cricketexchange%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Crex%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ecrex-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Crunchyroll | `universal` | `morphe-patches` | `^crunchyroll-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.crunchyroll.crunchyroid%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Crunchyroll%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ecrunchyroll-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Dialer | `universal` | `revanced-patches` | `^dialer-universal-revanced\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.google.android.dialer%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Dialer%20%28revanced-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Edialer-universal-revanced%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Disney Plus | `universal` | `morphe-patches` | `^disney\-plus-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.disney.disneyplus%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Disney%20Plus%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Edisney%5C%5C%5C%5C-plus-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Documentscanner | `universal` | `paresh` | `^documentscanner-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.cv.docscanner%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Documentscanner%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Edocumentscanner-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Duolingo | `universal` | `morphe-patches` | `^duolingo-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.duolingo%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Duolingo%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eduolingo-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Earphone | `universal` | `revanced-patches` | `^earphone-universal-revanced\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.wixsite.ut_app.utalarm%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Earphone%20%28revanced-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eearphone-universal-revanced%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Eggbun | `universal` | `morphe-patches` | `^eggbun-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22kr.eggbun.eggconvo%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Eggbun%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eeggbun-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Eyecon | `universal` | `paresh` | `^eyecon-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.eyecon.global%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Eyecon%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eeyecon-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Fing | `universal` | `paresh` | `^fing-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.overlook.android.fing%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Fing%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Efing-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Flatastic | `universal` | `revanced-patches` | `^flatastic-universal-revanced\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.flatastic.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Flatastic%20%28revanced-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eflatastic-universal-revanced%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Fotmob | `universal` | `morphe-patches` | `^fotmob-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.mobilefootie.wc2010%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Fotmob%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Efotmob-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Fxfile | `universal` | `dropped` | `^fxfile-universal-dropped-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22nextapp.fx%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Fxfile%20%28dropped%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Efxfile-universal-dropped-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Gamehub | `universal` | `liaralabs` | `^gamehub-universal-liaralabs-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.xiaoji.egggame%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Gamehub%20%28liaralabs%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Egamehub-universal-liaralabs-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Geocaching | `universal` | `morphe-patches` | `^geocaching-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.groundspeak.geocaching.intro%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Geocaching%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Egeocaching-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Google News | `universal` | `morphe-patches` | `^google\-news-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.google.android.apps.magazines%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Google%20News%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Egoogle%5C%5C%5C%5C-news-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Hellochinese | `universal` | `morphe-patches` | `^hellochinese-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.hellochinese%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Hellochinese%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ehellochinese-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Hevy | `universal` | `morphe-patches` | `^hevy-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.hevy%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Hevy%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ehevy-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Ibs Paint | `universal` | `morphe-patches` | `^ibs_paint-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22jp.ne.ibis.ibispaintx.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Ibs%20Paint%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eibs_paint-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Icon Pack Studio | `universal` | `morphe-patches` | `^icon\-pack\-studio-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22ginlemon.iconpackstudio%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Icon%20Pack%20Studio%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eicon%5C%5C%5C%5C-pack%5C%5C%5C%5C-studio-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Icon Packer | `universal` | `morphe-patches` | `^icon\-packer-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22cn.ommiao.iconpacker%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Icon%20Packer%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eicon%5C%5C%5C%5C-packer-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Instagram | `arm64-v8a` | `piko-patches` | `^instagram-arm64\-v8a-piko\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.instagram.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Instagram%20%28piko-patches%2C%20arm64-v8a%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Einstagram-arm64%5C%5C%5C%5C-v8a-piko%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Instagram | `armeabi-v7a` | `piko-patches` | `^instagram-armeabi\-v7a-piko\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.instagram.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Instagram%20%28piko-patches%2C%20armeabi-v7a%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Einstagram-armeabi%5C%5C%5C%5C-v7a-piko%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Kakaotalk | `universal` | `revanced-patches` | `^kakaotalk-universal-revanced\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.kakao.talk%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Kakaotalk%20%28revanced-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ekakaotalk-universal-revanced%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Kicker | `universal` | `revanced-patches` | `^kicker-universal-revanced\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.netbiscuits.kicker%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Kicker%20%28revanced-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ekicker-universal-revanced%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Komoot | `universal` | `morphe-patches` | `^komoot-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22de.komoot.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Komoot%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ekomoot-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Letterboxd | `universal` | `morphe-patches` | `^letterboxd-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.letterboxd.letterboxd%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Letterboxd%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eletterboxd-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Lingory | `universal` | `morphe-patches` | `^lingory-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22org.languageapp.lingory%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Lingory%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Elingory-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Lumina | `universal` | `paresh` | `^lumina-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.lumina.wallpapers%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Lumina%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Elumina-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Lyfta | `universal` | `morphe-patches` | `^lyfta-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.lyfta%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Lyfta%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Elyfta-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Macrodroid | `universal` | `paresh` | `^macrodroid-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.arlosoft.macrodroid%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Macrodroid%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emacrodroid-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Macrofactor | `universal` | `morphe-patches` | `^macrofactor-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.sbs.diet%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Macrofactor%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emacrofactor-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Macrofactor Workout | `universal` | `morphe-patches` | `^macrofactor\-workout-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.sbs.train%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Macrofactor%20Workout%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emacrofactor%5C%5C%5C%5C-workout-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Mapy | `universal` | `morphe-patches` | `^mapy-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22cz.seznam.mapy%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Mapy%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emapy-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Mark | `universal` | `paresh` | `^mark-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.markOne.ss_app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Mark%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emark-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Meme | `universal` | `morphe-patches` | `^meme-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.zombodroid.MemeGenerator%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Meme%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ememe-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Messenger | `universal` | `morphe-patches` | `^messenger-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.facebook.orca%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Messenger%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emessenger-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Mimo | `universal` | `morphe-patches` | `^mimo-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.getmimo%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Mimo%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emimo-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Mirinae | `universal` | `morphe-patches` | `^mirinae-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.mirinae.mirinae%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Mirinae%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emirinae-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Mladinska | `universal` | `revanced-patches` | `^mladinska-universal-revanced\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.mladinska.mkplus%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Mladinska%20%28revanced-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emladinska-universal-revanced%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| My Expenses | `universal` | `morphe-patches` | `^my\-expenses-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22org.totschnig.myexpenses%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22My%20Expenses%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emy%5C%5C%5C%5C-expenses-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Myfitnesspal | `universal` | `morphe-patches` | `^myfitnesspal-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.myfitnesspal.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Myfitnesspal%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emyfitnesspal-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Niagara | `universal` | `morphe-patches` | `^niagara-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22bitpit.launcher%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Niagara%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eniagara-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Nomone | `universal` | `morphe-patches` | `^nomone-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22nom.vrd%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Nomone%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Enomone-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Nova | `universal` | `dropped` | `^nova-universal-dropped-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.teslacoilsw.launcher%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Nova%20%28dropped%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Enova-universal-dropped-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Number | `universal` | `revanced-android-6-7` | `^number-universal-revanced\-android\-6\-7-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.pryshedko.mtisland%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Number%20%28revanced-android-6-7%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Enumber-universal-revanced%5C%5C%5C%5C-android%5C%5C%5C%5C-6%5C%5C%5C%5C-7-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Pandora | `universal` | `morphe-patches` | `^pandora-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.pandora.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Pandora%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Epandora-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Park4Night | `universal` | `morphe-patches` | `^park4night-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22fr.tramb.park4night%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Park4Night%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Epark4night-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Photomath | `universal` | `morphe-patches` | `^photomath-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.microblink.photomath%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Photomath%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ephotomath-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Pinterest | `universal` | `morphe-patches` | `^pinterest-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.pinterest%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Pinterest%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Epinterest-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Pixiv | `universal` | `morphe-patches` | `^pixiv-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22jp.pxv.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Pixiv%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Epixiv-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Podcast | `universal` | `morphe-patches` | `^podcast-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.bambuna.podcastaddict%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Podcast%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Epodcast-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Pokecardex | `arm64-v8a` | `morphe-patches` | `^pokecardex-arm64\-v8a-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.application.pokecardex%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Pokecardex%20%28morphe-patches%2C%20arm64-v8a%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Epokecardex-arm64%5C%5C%5C%5C-v8a-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Pokecardex | `armeabi-v7a` | `morphe-patches` | `^pokecardex-armeabi\-v7a-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.application.pokecardex%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Pokecardex%20%28morphe-patches%2C%20armeabi-v7a%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Epokecardex-armeabi%5C%5C%5C%5C-v7a-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Prime Video | `universal` | `morphe-patches` | `^prime\-video-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.amazon.avod.thirdpartyclient%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Prime%20Video%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eprime%5C%5C%5C%5C-video-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Prompter | `universal` | `paresh` | `^prompter-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.solid.teleprompter%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Prompter%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eprompter-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Proton Mail | `universal` | `morphe-patches` | `^proton\-mail-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22ch.protonmail.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Proton%20Mail%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eproton%5C%5C%5C%5C-mail-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Proton Vpn | `universal` | `morphe-patches` | `^proton\-vpn-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22ch.protonvpn.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Proton%20Vpn%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eproton%5C%5C%5C%5C-vpn-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Pydroid | `universal` | `morphe-patches` | `^pydroid-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22ru.iiec.pydroid3%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Pydroid%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Epydroid-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Rar | `universal` | `morphe-patches` | `^rar-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.rarlab.rar%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Rar%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Erar-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Reddit | `universal` | `morphe` | `^reddit-universal-morphe-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.reddit.frontpage%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Reddit%20%28morphe%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ereddit-universal-morphe-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Smart Launcher | `universal` | `morphe-patches` | `^smart_launcher-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22ginlemon.flowerfree%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Smart%20Launcher%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Esmart_launcher-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Snorelab | `universal` | `morphe-patches` | `^snorelab-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.snorelab.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Snorelab%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Esnorelab-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Sofascore | `universal` | `morphe-patches` | `^sofascore-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.sofascore.results%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Sofascore%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Esofascore-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Solid | `universal` | `morphe-patches` | `^solid-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22pl.solidexplorer2%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Solid%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Esolid-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Soundcloud | `universal` | `morphe-patches` | `^soundcloud-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.soundcloud.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Soundcloud%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Esoundcloud-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Splitwise | `universal` | `revanced-patches` | `^splitwise-universal-revanced\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.Splitwise.SplitwiseMobile%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Splitwise%20%28revanced-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Esplitwise-universal-revanced%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Starsense | `universal` | `paresh` | `^starsense-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.celestron.skybox%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Starsense%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Estarsense-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Strava | `universal` | `morphe-patches` | `^strava-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.strava%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Strava%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Estrava-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Telegram | `universal` | `paresh` | `^telegram-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22org.telegram.messenger.web%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Telegram%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Etelegram-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Teuida | `universal` | `morphe-patches` | `^teuida-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22net.teuida.teuida%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Teuida%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eteuida-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Threads | `universal` | `morphe-patches` | `^threads-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.instagram.barcelona%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Threads%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ethreads-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Ticktick | `universal` | `paresh` | `^ticktick-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.ticktick.task%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Ticktick%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eticktick-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Tiktok | `universal` | `morphe-patches` | `^tiktok-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.zhiliaoapp.musically%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Tiktok%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Etiktok-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Trakt | `universal` | `revanced-patches` | `^trakt-universal-revanced\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22tv.trakt.trakt%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Trakt%20%28revanced-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Etrakt-universal-revanced%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Ttmik Stories | `universal` | `morphe-patches` | `^ttmik\-stories-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22app.ttmikstories.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Ttmik%20Stories%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ettmik%5C%5C%5C%5C-stories-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Tumblr | `universal` | `morphe-patches` | `^tumblr-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.tumblr%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Tumblr%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Etumblr-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Ventusky | `universal` | `morphe-patches` | `^ventusky-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22cz.ackee.ventusky%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Ventusky%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eventusky-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Vn | `universal` | `paresh` | `^vn-universal-paresh-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.frontrow.vlog%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Vn%20%28paresh%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Evn-universal-paresh-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Wallcraft | `universal` | `morphe-patches` | `^wallcraft-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.wallpaperscraft.wallpaper%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Wallcraft%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ewallcraft-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Webster | `universal` | `morphe-patches` | `^webster-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.merriamwebster%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Webster%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ewebster-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Windscribe | `universal` | `morphe-patches` | `^windscribe-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.windscribe.vpn%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Windscribe%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ewindscribe-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Windy | `universal` | `morphe-patches` | `^windy-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.windyty.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Windy%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ewindy-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Wps Office | `universal` | `morphe-patches` | `^wps\-office-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22cn.wps.moffice_eng%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Wps%20Office%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Ewps%5C%5C%5C%5C-office-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Xodo | `universal` | `morphe-patches` | `^xodo-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.xodo.pdf.reader%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Xodo%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Exodo-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Xrecorder | `universal` | `morphe-patches` | `^xrecorder-universal-morphe\-patches-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22videoeditor.videorecorder.screenrecorder%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Xrecorder%20%28morphe-patches%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Exrecorder-universal-morphe%5C%5C%5C%5C-patches-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Youtube | `universal` | `morphe` | `^youtube-universal-morphe-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.google.android.youtube%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Youtube%20%28morphe%2C%20universal%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eyoutube-universal-morphe-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Youtube Music | `arm64-v8a` | `morphe` | `^youtube\-music-arm64\-v8a-morphe-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.google.android.apps.youtube.music%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Youtube%20Music%20%28morphe%2C%20arm64-v8a%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eyoutube%5C%5C%5C%5C-music-arm64%5C%5C%5C%5C-v8a-morphe-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |
| Youtube Music | `armeabi-v7a` | `morphe` | `^youtube\-music-armeabi\-v7a-morphe-v.*\.apk$` | [Import](obtainium://app/%7B%22id%22%3A%22com.google.android.apps.youtube.music%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMacka323%2FMorphe-AutoBuilds%22%2C%22author%22%3A%22Macka323%22%2C%22name%22%3A%22Youtube%20Music%20%28morphe%2C%20armeabi-v7a%29%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eyoutube%5C%5C%5C%5C-music-armeabi%5C%5C%5C%5C-v7a-morphe-v.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Atrue%2C%5C%22releaseDateAsVersion%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%7D%22%7D) |

</details>

---

## ✨ Key Features

This repository utilizes a robust Python-based pipeline to ensure high reliability and optimization.

* **Fully Automated:** GitHub Actions workflow executes daily at 06:00 UTC, requiring zero manual intervention.
* **Architecture Optimization:** Builds specific `arm64-v8a`, `armeabi-v7a`, and `universal` APKs to reduce file size and improve performance on target devices.
* **Multi-Source Strategy:** Intelligent fetching from APKMirror, APKPure, and Uptodown ensures high success rates even if one source is down. Uptodown downloads resolve through its mobile API, which is not behind the Turnstile challenge that now guards the website download flow.
* **Granular Build Control:** Simple text-based configuration allows for precise inclusion or exclusion of specific build options.
* **Smart Failover:** The system automatically switches download sources if a fetch attempt fails.
* **Auto-Signing:** All APKs are signed with a consistent public keystore, making them ready to install immediately.
* **Clean Release Cycle:** Previous releases are replaced rather than archived, preventing clutter and making it easy for external managers (like Orion) to track updates.

---

## 🛠️ Repository Structure

```text
Morphe-AutoBuilds/
├── .github/workflows/      # GitHub Actions automation
│   ├── patch.yml           # Daily automated builds (06:00 UTC)
│   └── manual-patch.yml    # Manual trigger workflow
├── apps/                   # APK source configurations
│   ├── apkmirror/          # APKMirror definitions
│   ├── apkpure/            # APKPure definitions
│   └── uptodown/           # UptoDown definitions
├── patches/                # Build option rules
├── sources/                # Morphe tool source definitions
├── src/                    # Core Python build logic
├── arch-config.json        # Architecture build matrix
├── patch-config.json       # App build configuration
└── requirements.txt        # Project dependencies

```

---

## ⚙️ Configuration Guide

This builder is highly configurable. You can adjust the following files to customize the build output.

### 1. App Selection (`patch-config.json`)

Define which applications the pipeline should attempt to build.

```json
{
  "patch_list": [
    { "app_name": "youtube", "source": "morphe" },
    { "app_name": "youtube-music", "source": "morphe" },
    { "app_name": "X", "source": "crimera" }
  ]
}

```

### 2. Architecture Matrix (`arch-config.json`)

Specify which CPU architectures to target for each application.

```json
[
  {
    "app_name": "youtube",
    "source": "morphe",
    "arches": ["arm64-v8a", "armeabi-v7a", "universal"]
  },
  {
    "app_name": "youtube-music",
    "source": "morphe",
    "arches": ["arm64-v8a", "armeabi-v7a"]
  }
]

```

### 3. Source Definitions

Located in the `apps/` directory. Example for `apps/apkmirror/youtube.json`:

```json
{
  "org": "google-inc",
  "name": "youtube",
  "type": "APK",
  "arch": "universal",
  "dpi": "nodpi",
  "package": "com.google.android.youtube",
  "version": ""
}

```

### When an app cannot be built

Patch authors name the exact build they support (`versionCodes: …`). Mirrors
often publish a *different* upload under the same version string, and some patch
sources drop apps entirely. Neither is a pipeline defect, so:

* the nightly run **skips** that app with a `⚠️ SKIPPED <app>: …` block naming
  the required versionCode and what each source offered, keeps the previously
  published APK in place, and the job still succeeds;
* manual runs set `STRICT_BUILD=true`, so the job fails when you ask for one
  app and it cannot be produced.

This means a red build now means a real pipeline problem, not upstream churn.

### Update detection

`scripts/check_app_updates.py` rebuilds an app when any of these is true:

* **The patch source published something new** — the source signature combines
  the release tag/date/assets (and, for GitHub, the default-branch commit SHA),
  so new releases, re-uploaded assets and plain commits all trigger a rebuild.
* **The patches declare support for a newer app version** — when a patch source
  publishes a machine-readable patches list, its highest non-experimental target
  is compared with the version that was actually built.
* **The patches are version-agnostic and the app itself was updated** — the
  builder records `version_agnostic: true` in the build records when it used the
  store's newest version (because the CLI declared no specific versions). Only
  those entries are compared against the store's latest version, so apps whose
  patches target specific versions never rebuild on every store bump.

Apps with a pinned `version` in their app config are never rebuilt by store
changes. The version-agnostic flag is written by the first build after this
change and carried forward in `manifest.json` from then on.

The patching CLI (`morphe-cli` / `revanced-cli`) is **not** part of an app's
signature: it is re-downloaded on every build anyway, and it publishes several
releases a day, so tracking it rebuilt the whole catalog daily while patches and
app versions were unchanged. Set `TOOL_SIGNATURE=minor` to rebuild once per CLI
major.minor, or `TOOL_SIGNATURE=exact` for the old behaviour.

### Build identity (versionCode)

Mirrors publish several uploads under one version *name*. The patch CLI prints
the exact builds it supports (`… [versionCodes: ARM64_V8A=385811006] …`); a
download whose `versionCode` differs is rejected with a logged reason and the
next source is tried, instead of patching it and silently applying 0 patches.
APKPure entries are filtered by their reported build *before* downloading.
`src/utils.py:read_version_code` reads the manifest from a standalone APK or
from the base APK inside an XAPK/APKM bundle.

### GitLab release updates

[`scripts/gitlab_publish_release.py`](scripts/gitlab_publish_release.py) updates
the GitLab `latest` release incrementally:

* the `latest` tag is **never moved or deleted** during a publish — in GitLab
  that deletes the release and every asset link on it;
* only the rebuilt APKs' links are added or replaced; other apps stay untouched;
* APKs the current `manifest.json` no longer references are deleted — older
  versions of rebuilt apps, leftovers from retired sources, and tool APKs — so
  the release only ever holds one current build per tracked app/architecture;
* the prune refuses to run if none of the kept APKs exist in the registry, so a
  half-written manifest can never wipe the release;
* a manual publish (no manifest in the bundle) only drops older versions of the
  same app/arch/patch build, never other apps.

To clean up immediately without waiting for the nightly run, dispatch
*Rebuild GitLab Release Links* with `prune` enabled
([rebuild-gitlab-links.yml](.github/workflows/rebuild-gitlab-links.yml)), which
runs `gitlab_publish_release.py --prune-only`.
* links lost by an earlier failed run are repaired from the package registry;
* superseded versions of the *same* app/architecture/patch build are pruned, and
  duplicate package-registry entries are collapsed;
* the post-publish check fails if any registry APK has no release link or if the
  manifest references an APK that no longer exists.

### Uptodown downloads (mobile API)

Uptodown moved its website download flow behind Cloudflare Turnstile in
mid/late 2026. Direct `curl`/`wget` requests, and therefore shared
GitHub-hosted runner IPs, are treated as high risk and cannot pass that
challenge. The pipeline therefore resolves Uptodown downloads through the same
anonymous API the official Android app uses, as
[Obtainium](https://github.com/ImranR98/Obtainium) does:

1. `POST https://www.uptodown.app/eapi/auth/token` with a signed anonymous
   identifier (`HMAC-SHA256` over a unix timestamp) returns a short-lived
   bearer token.
2. `GET /eapi/apps/<app code>/file/<file id>/downloadUrl` resolves a catalog
   file id to a signed `dw.uptodown.com` URL that serves the APK/XAPK directly.

The catalog HTML is still used to discover the app code, versions, and file
ids; the HTML download-button flow and FlareSolverr remain only as fallbacks.
Implementation: [`src/uptodown_api.py`](src/uptodown_api.py), wired into
[`src/uptodown.py`](src/uptodown.py).

The anonymous client credentials can rotate, so they are overridable without a
code change (set them as repository variables or step `env`):

| Variable | Purpose | Default |
| --- | --- | --- |
| `UPTODOWN_API_CLIENT_VERSION` | Android client version sent as `Identificador-Version` | `739` |
| `UPTODOWN_API_HMAC_KEY` | Anonymous client signing key | built-in |
| `UPTODOWN_API_USER_AGENT` | Android `Dalvik` user agent | built-in |
| `UPTODOWN_API_HOST` | API host | `https://www.uptodown.app` |

Offline regression: `python tests/test_uptodown_api.py`.

### Play Store update protection

TikTok, Twitter and X builds set `android:versionCode` to `2147483647` before
alignment and signing, matching Morphe's **Disable Play Store updates** patch.
Package IDs, `versionName`, patch selection and the existing signing key stay
unchanged. This prevents ordinary higher-version Play Store update offers; it
is not a root-level detach and does not erase Play Store's cached listings.

Future protected builds can replace protected installs at the same version code.
Returning to a stock/lower-version-code build requires uninstalling first (with
potential data loss). Orion's current update detection compares `versionName`,
so the fixed code does not hide newer Orion versions. When first deploying this
change, force a full rebuild so the incremental release does not carry over old
APKs.

Requires Android SDK `zipalign` with 16 KB page-alignment support alongside
`apksigner`. Run the offline regression check with
`python tests/test_play_updates.py`.

### 4. Build Options

Located in `patches/`. Example for `patches/youtube-morphe.txt`. Use `+` to force include and `-` to exclude.

```text
# Essential options
+ microg-support
+ premium-heading
+ hide-infocard-suggestions

# Exclusions
- custom-branding
- amoled

```

### ABI selection policy

Every app is built along one preference order:

```text
universal -> arm64-v8a -> armeabi-v7a
```

* A **universal** APK installs on every device, so it is attempted first.
* If no source can produce it (for example when the only download for a version
  is a 32-bit split), the build is retried as **arm64-v8a**, and only if that
  also fails as **armeabi-v7a**. The pipeline never silently ships a lower-ABI
  build under the `universal` name.
* Explicit entries in [`arch-config.json`](arch-config.json) are still honoured:
  an app listed for `arm64-v8a` and `armeabi-v7a` produces both, and each target
  falls back down the same order if it cannot be built.
* When a mirror publishes several builds for the same ABI, the newest Android
  baseline wins (Facebook, for example, ships separate Android 9+ and Android
  11+ arm64 bundles, and its patches only work on the newer one).
* If the patch CLI declares `versionCodes:` for the app, the mirror upload with
  that exact versionCode is preferred over other uploads of the same version
  string (mirrors often publish several builds for one version).

The order lives in [`src/downloader.py`](src/downloader.py) (`ARCH_PRIORITY`,
`fallback_arches`) and is applied by the build loop in
[`src/__main__.py`](src/__main__.py). Offline regression:
`python tests/test_arch_fallback.py`.

If a patch bundle reports **no compatible versions** for an app, the build now
stops immediately with an explicit error instead of downloading the store's
latest APK and refusing to sign an unpatched result — that usually means the
app's patch source dropped support (or was never updated) for that package.

---

## 🚀 Local Build Instructions

If you prefer to build the APKs on your own machine, follow these steps.

### Prerequisites

* Python 3.11 or higher
* Java Runtime Environment (JRE)
* `zip` utility
* `apksigner` (part of Android SDK Build-Tools)

### Installation & Execution

1. **Clone the repository:**
```bash
git clone https://github.com/RookieEnough/morphe-AutoBuilds.git
cd Morphe-AutoBuilds

```


2. **Install dependencies:**
```bash
pip install -r requirements.txt
pip install requests beautifulsoup4

```


3. **Run the build:**
You can build for a specific app and source.
```bash
export APP_NAME="youtube"
export SOURCE="morphe"
python -m src

```


4. **Target specific architecture (Optional):**
```bash
export APP_NAME="youtube"
export SOURCE="morphe"
export ARCH="arm64-v8a"  # Options: arm64-v8a, armeabi-v7a, universal
python -m src

```



---

## 🔄 GitHub Actions Workflows

### Daily Automated Build (`patch.yml`)

* **Schedule:** Runs daily at 06:00 UTC.
* **Function:** Iterates through all configured apps and architectures.
* **Output:** Refreshed build outputs for the configured apps.

### Manual Build (`manual-patch.yml`)

* **Trigger:** Manually via the GitHub Actions "Run workflow" button.
* **Capabilities:**
* Target specific apps.
* Target specific architectures.
* Force specific APK versions.
* Option to update the public release or just build artifacts.



---

## 🤝 Contributing

Contributions to improve the toolchain or add support for new apps are welcome.

1. **Fork** the repository.
2. **Create** a feature branch (`git checkout -b feature/new-app`).
3. **Test** your changes locally using the Python scripts.
4. **Commit** your changes (`git commit -m "Add support for new-app"`).
5. **Push** to the branch (`git push origin feature/new-app`).
6. **Open** a Pull Request.

---

## ⚠️ Disclaimer & Legal

> **Important:** This repository is a build-automation toolkit. It contains **no APK files, no binaries, and no copyrighted media** of any kind. Nothing here is a downloadable app.

* **No binaries hosted:** All build outputs are produced locally or in CI and are never committed to this repository.
* **Educational purpose:** The workflows and scripts are provided for educational and research purposes, to demonstrate automated Android build pipelines.
* **Affiliation:** This project is **not** affiliated with the Morphe Team or with any app publisher whose software it can process.
* **Your responsibility:** You are responsible for complying with the licenses and terms of service of the apps and build sources you choose to use. Do not redistribute builds in ways that violate those terms.
* **Use at your own risk:** Builds are generated automatically from third-party sources and may contain experimental features.
* **GmsCore:** Morphe's MicroG-RE is required for these non-root apps to function correctly.

---

<div align="center">

**If you found this project helpful, please consider giving it a ⭐ Star.**  
<br>
**Made with 💜 by RookieZ**

