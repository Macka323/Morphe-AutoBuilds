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

### 📲 Obtainium Import URLs

Click any **Import** link below on Android with [Obtainium](https://github.com/ImranR98/Obtainium) installed to add that app directly. Each link uses a version-agnostic `apkFilterRegEx` so future releases are matched automatically.


| App | Architecture | Patch Source | APK Filter Regex | Obtainium |
| --- | --- | --- | --- | --- |
| MicroG-RE (icon) | `arm64-v8a` | `MorpheApp/MicroG-RE` | `^microg-.*-icon-arm64-v8a\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.revanced.android.gms%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMorpheApp%252FMicroG-RE%2522%252C%2522author%2522%253A%2522MorpheApp%2522%252C%2522name%2522%253A%2522MicroG-RE%2520%2528icon%2529%2520%2528arm64-v8a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emicrog-.%252A-icon-arm64-v8a%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| MicroG-RE (icon) | `armeabi-v7a` | `MorpheApp/MicroG-RE` | `^microg-.*-icon-armeabi-v7a\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.revanced.android.gms%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMorpheApp%252FMicroG-RE%2522%252C%2522author%2522%253A%2522MorpheApp%2522%252C%2522name%2522%253A%2522MicroG-RE%2520%2528icon%2529%2520%2528armeabi-v7a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emicrog-.%252A-icon-armeabi-v7a%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| MicroG-RE (noicon) | `arm64-v8a` | `MorpheApp/MicroG-RE` | `^microg-.*-noicon-arm64-v8a\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.revanced.android.gms%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMorpheApp%252FMicroG-RE%2522%252C%2522author%2522%253A%2522MorpheApp%2522%252C%2522name%2522%253A%2522MicroG-RE%2520%2528noicon%2529%2520%2528arm64-v8a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emicrog-.%252A-noicon-arm64-v8a%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| MicroG-RE (noicon) | `armeabi-v7a` | `MorpheApp/MicroG-RE` | `^microg-.*-noicon-armeabi-v7a\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.revanced.android.gms%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMorpheApp%252FMicroG-RE%2522%252C%2522author%2522%253A%2522MorpheApp%2522%252C%2522name%2522%253A%2522MicroG-RE%2520%2528noicon%2529%2520%2528armeabi-v7a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emicrog-.%252A-noicon-armeabi-v7a%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| MicroG-RE (noicon) | `universal` | `MorpheApp/MicroG-RE` | `^microg-.*-noicon\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.revanced.android.gms%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMorpheApp%252FMicroG-RE%2522%252C%2522author%2522%253A%2522MorpheApp%2522%252C%2522name%2522%253A%2522MicroG-RE%2520%2528noicon%2529%2520%2528universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emicrog-.%252A-noicon%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| MicroG-RE (icon) | `universal` | `MorpheApp/MicroG-RE` | `^microg-[0-9.]+\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.revanced.android.gms%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMorpheApp%252FMicroG-RE%2522%252C%2522author%2522%253A%2522MorpheApp%2522%252C%2522name%2522%253A%2522MicroG-RE%2520%2528icon%2529%2520%2528universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emicrog-%255B0-9.%255D%252B%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Aiocal | `universal` | `morphe-patches` | `^aiocal-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.morphe.autobuilds.aiocal%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Aiocal%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eaiocal-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Alarmo | `universal` | `paresh` | `^alarmo-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.bytesong.missionalarm%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Alarmo%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ealarmo-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Avocards | `universal` | `morphe-patches` | `^avocards-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.avocards%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Avocards%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eavocards-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Bussu | `universal` | `morphe-patches` | `^bussu-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.busuu.android.enc%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Bussu%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ebussu-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Cake | `universal` | `morphe-patches` | `^cake-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522me.mycake%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Cake%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ecake-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Calistree | `universal` | `morphe-patches` | `^calistree-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.calistree.calistree%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Calistree%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ecalistree-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Camscanner | `universal` | `morphe-patches` | `^camscanner-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.intsig.camscanner%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Camscanner%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ecamscanner-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Chargeprice | `universal` | `morphe-patches` | `^chargeprice-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522fr.chargeprice.app%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Chargeprice%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Echargeprice-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Crex | `universal` | `paresh` | `^crex-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522in.cricketexchange.app.cricketexchange%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Crex%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ecrex-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Crunchyroll | `universal` | `morphe-patches` | `^crunchyroll-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.crunchyroll.crunchyroid%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Crunchyroll%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ecrunchyroll-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Dialer | `universal` | `revanced-patches` | `^dialer-universal-revanced\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.google.android.dialer%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Dialer%2520%2528revanced-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Edialer-universal-revanced%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Disney Plus | `universal` | `morphe-patches` | `^disney\-plus-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.disney.disneyplus%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Disney%2520Plus%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Edisney%255C%255C%255C%255C-plus-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Documentscanner | `universal` | `paresh` | `^documentscanner-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.cv.docscanner%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Documentscanner%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Edocumentscanner-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Duolingo | `universal` | `morphe-patches` | `^duolingo-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.duolingo%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Duolingo%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eduolingo-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Earphone | `universal` | `revanced-patches` | `^earphone-universal-revanced\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.wixsite.ut_app.utalarm%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Earphone%2520%2528revanced-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eearphone-universal-revanced%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Eggbun | `universal` | `morphe-patches` | `^eggbun-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522kr.eggbun.eggconvo%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Eggbun%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eeggbun-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Eyecon | `universal` | `paresh` | `^eyecon-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.eyecon.global%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Eyecon%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eeyecon-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Fing | `universal` | `paresh` | `^fing-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.overlook.android.fing%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Fing%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Efing-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Flatastic | `universal` | `revanced-patches` | `^flatastic-universal-revanced\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.flatastic.app%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Flatastic%2520%2528revanced-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eflatastic-universal-revanced%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Fotmob | `universal` | `morphe-patches` | `^fotmob-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.mobilefootie.wc2010%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Fotmob%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Efotmob-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Fxfile | `universal` | `dropped` | `^fxfile-universal-dropped-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522nextapp.fx%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Fxfile%2520%2528dropped%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Efxfile-universal-dropped-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Gamehub | `universal` | `liaralabs` | `^gamehub-universal-liaralabs-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.xiaoji.egggame%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Gamehub%2520%2528liaralabs%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Egamehub-universal-liaralabs-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Geocaching | `universal` | `morphe-patches` | `^geocaching-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.groundspeak.geocaching.intro%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Geocaching%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Egeocaching-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Google News | `universal` | `morphe-patches` | `^google\-news-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.google.android.apps.magazines%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Google%2520News%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Egoogle%255C%255C%255C%255C-news-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Hellochinese | `universal` | `morphe-patches` | `^hellochinese-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.hellochinese%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Hellochinese%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ehellochinese-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Hevy | `universal` | `morphe-patches` | `^hevy-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.hevy%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Hevy%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ehevy-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Ibs Paint | `universal` | `morphe-patches` | `^ibs_paint-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522jp.ne.ibis.ibispaintx.app%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Ibs%2520Paint%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eibs_paint-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Icon Pack Studio | `universal` | `morphe-patches` | `^icon\-pack\-studio-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522ginlemon.iconpackstudio%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Icon%2520Pack%2520Studio%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eicon%255C%255C%255C%255C-pack%255C%255C%255C%255C-studio-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Icon Packer | `universal` | `morphe-patches` | `^icon\-packer-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522cn.ommiao.iconpacker%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Icon%2520Packer%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eicon%255C%255C%255C%255C-packer-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Instagram | `arm64-v8a` | `piko-patches` | `^instagram-arm64\-v8a-piko\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.instagram.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Instagram%2520%2528piko-patches%252C%2520arm64-v8a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Einstagram-arm64%255C%255C%255C%255C-v8a-piko%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Instagram | `armeabi-v7a` | `piko-patches` | `^instagram-armeabi\-v7a-piko\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.instagram.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Instagram%2520%2528piko-patches%252C%2520armeabi-v7a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Einstagram-armeabi%255C%255C%255C%255C-v7a-piko%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Kakaotalk | `universal` | `revanced-patches` | `^kakaotalk-universal-revanced\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.kakao.talk%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Kakaotalk%2520%2528revanced-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ekakaotalk-universal-revanced%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Kicker | `universal` | `revanced-patches` | `^kicker-universal-revanced\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.netbiscuits.kicker%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Kicker%2520%2528revanced-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ekicker-universal-revanced%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Komoot | `universal` | `morphe-patches` | `^komoot-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522de.komoot.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Komoot%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ekomoot-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Letterboxd | `universal` | `morphe-patches` | `^letterboxd-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.letterboxd.letterboxd%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Letterboxd%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eletterboxd-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Lingory | `universal` | `morphe-patches` | `^lingory-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522org.languageapp.lingory%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Lingory%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Elingory-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Lumina | `universal` | `paresh` | `^lumina-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.lumina.wallpapers%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Lumina%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Elumina-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Lyfta | `universal` | `morphe-patches` | `^lyfta-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.lyfta%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Lyfta%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Elyfta-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Macrodroid | `universal` | `paresh` | `^macrodroid-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.arlosoft.macrodroid%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Macrodroid%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emacrodroid-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Macrofactor | `universal` | `morphe-patches` | `^macrofactor-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.sbs.diet%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Macrofactor%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emacrofactor-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Macrofactor Workout | `universal` | `morphe-patches` | `^macrofactor\-workout-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.sbs.train%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Macrofactor%2520Workout%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emacrofactor%255C%255C%255C%255C-workout-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Mapy | `universal` | `morphe-patches` | `^mapy-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522cz.seznam.mapy%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Mapy%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emapy-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Mark | `universal` | `paresh` | `^mark-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.markOne.ss_app%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Mark%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emark-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Meme | `universal` | `morphe-patches` | `^meme-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.zombodroid.MemeGenerator%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Meme%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ememe-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Messenger | `universal` | `morphe-patches` | `^messenger-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.facebook.orca%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Messenger%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emessenger-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Mimo | `universal` | `morphe-patches` | `^mimo-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.getmimo%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Mimo%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emimo-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Mirinae | `universal` | `morphe-patches` | `^mirinae-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.mirinae.mirinae%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Mirinae%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emirinae-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Mladinska | `universal` | `revanced-patches` | `^mladinska-universal-revanced\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.mladinska.mkplus%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Mladinska%2520%2528revanced-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emladinska-universal-revanced%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| My Expenses | `universal` | `morphe-patches` | `^my\-expenses-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522org.totschnig.myexpenses%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522My%2520Expenses%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emy%255C%255C%255C%255C-expenses-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Myfitnesspal | `universal` | `morphe-patches` | `^myfitnesspal-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.myfitnesspal.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Myfitnesspal%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Emyfitnesspal-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Niagara | `universal` | `morphe-patches` | `^niagara-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522bitpit.launcher%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Niagara%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eniagara-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Nomone | `universal` | `morphe-patches` | `^nomone-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522nom.vrd%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Nomone%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Enomone-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Nova | `universal` | `dropped` | `^nova-universal-dropped-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.teslacoilsw.launcher%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Nova%2520%2528dropped%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Enova-universal-dropped-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Number | `universal` | `revanced-android-6-7` | `^number-universal-revanced\-android\-6\-7-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.pryshedko.mtisland%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Number%2520%2528revanced-android-6-7%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Enumber-universal-revanced%255C%255C%255C%255C-android%255C%255C%255C%255C-6%255C%255C%255C%255C-7-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Pandora | `universal` | `morphe-patches` | `^pandora-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.pandora.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Pandora%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Epandora-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Park4Night | `universal` | `morphe-patches` | `^park4night-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522fr.tramb.park4night%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Park4Night%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Epark4night-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Photomath | `universal` | `morphe-patches` | `^photomath-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.microblink.photomath%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Photomath%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ephotomath-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Pinterest | `universal` | `morphe-patches` | `^pinterest-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.pinterest%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Pinterest%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Epinterest-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Pixiv | `universal` | `morphe-patches` | `^pixiv-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522jp.pxv.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Pixiv%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Epixiv-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Podcast | `universal` | `morphe-patches` | `^podcast-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.bambuna.podcastaddict%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Podcast%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Epodcast-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Pokecardex | `arm64-v8a` | `morphe-patches` | `^pokecardex-arm64\-v8a-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.application.pokecardex%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Pokecardex%2520%2528morphe-patches%252C%2520arm64-v8a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Epokecardex-arm64%255C%255C%255C%255C-v8a-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Pokecardex | `armeabi-v7a` | `morphe-patches` | `^pokecardex-armeabi\-v7a-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.application.pokecardex%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Pokecardex%2520%2528morphe-patches%252C%2520armeabi-v7a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Epokecardex-armeabi%255C%255C%255C%255C-v7a-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Prime Video | `universal` | `morphe-patches` | `^prime\-video-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.amazon.avod.thirdpartyclient%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Prime%2520Video%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eprime%255C%255C%255C%255C-video-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Prompter | `universal` | `paresh` | `^prompter-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.solid.teleprompter%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Prompter%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eprompter-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Proton Mail | `universal` | `morphe-patches` | `^proton\-mail-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522ch.protonmail.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Proton%2520Mail%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eproton%255C%255C%255C%255C-mail-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Proton Vpn | `universal` | `morphe-patches` | `^proton\-vpn-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522ch.protonvpn.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Proton%2520Vpn%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eproton%255C%255C%255C%255C-vpn-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Pydroid | `universal` | `morphe-patches` | `^pydroid-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522ru.iiec.pydroid3%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Pydroid%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Epydroid-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Rar | `universal` | `morphe-patches` | `^rar-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.rarlab.rar%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Rar%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Erar-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Reddit | `universal` | `morphe` | `^reddit-universal-morphe-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.reddit.frontpage%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Reddit%2520%2528morphe%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ereddit-universal-morphe-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Smart Launcher | `universal` | `morphe-patches` | `^smart_launcher-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522ginlemon.flowerfree%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Smart%2520Launcher%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Esmart_launcher-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Snorelab | `universal` | `morphe-patches` | `^snorelab-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.snorelab.app%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Snorelab%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Esnorelab-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Sofascore | `universal` | `morphe-patches` | `^sofascore-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.sofascore.results%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Sofascore%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Esofascore-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Solid | `universal` | `morphe-patches` | `^solid-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522pl.solidexplorer2%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Solid%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Esolid-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Soundcloud | `universal` | `morphe-patches` | `^soundcloud-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.soundcloud.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Soundcloud%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Esoundcloud-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Splitwise | `universal` | `revanced-patches` | `^splitwise-universal-revanced\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.Splitwise.SplitwiseMobile%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Splitwise%2520%2528revanced-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Esplitwise-universal-revanced%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Starsense | `universal` | `paresh` | `^starsense-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.celestron.skybox%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Starsense%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Estarsense-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Strava | `universal` | `morphe-patches` | `^strava-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.strava%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Strava%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Estrava-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Telegram | `universal` | `paresh` | `^telegram-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522org.telegram.messenger.web%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Telegram%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Etelegram-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Teuida | `universal` | `morphe-patches` | `^teuida-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522net.teuida.teuida%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Teuida%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eteuida-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Threads | `universal` | `morphe-patches` | `^threads-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.instagram.barcelona%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Threads%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ethreads-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Ticktick | `universal` | `paresh` | `^ticktick-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.ticktick.task%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Ticktick%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eticktick-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Tiktok | `universal` | `morphe-patches` | `^tiktok-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.zhiliaoapp.musically%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Tiktok%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Etiktok-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Trakt | `universal` | `revanced-patches` | `^trakt-universal-revanced\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522tv.trakt.trakt%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Trakt%2520%2528revanced-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Etrakt-universal-revanced%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Ttmik Stories | `universal` | `morphe-patches` | `^ttmik\-stories-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.ttmikstories.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Ttmik%2520Stories%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ettmik%255C%255C%255C%255C-stories-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Tumblr | `universal` | `morphe-patches` | `^tumblr-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.tumblr%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Tumblr%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Etumblr-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Ventusky | `universal` | `morphe-patches` | `^ventusky-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522cz.ackee.ventusky%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Ventusky%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eventusky-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Vn | `universal` | `paresh` | `^vn-universal-paresh-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.frontrow.vlog%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Vn%2520%2528paresh%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Evn-universal-paresh-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Wallcraft | `universal` | `morphe-patches` | `^wallcraft-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.wallpaperscraft.wallpaper%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Wallcraft%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ewallcraft-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Webster | `universal` | `morphe-patches` | `^webster-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.merriamwebster%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Webster%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ewebster-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Windscribe | `universal` | `morphe-patches` | `^windscribe-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.windscribe.vpn%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Windscribe%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ewindscribe-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Windy | `universal` | `morphe-patches` | `^windy-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.windyty.android%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Windy%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ewindy-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Wps Office | `universal` | `morphe-patches` | `^wps\-office-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522cn.wps.moffice_eng%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Wps%2520Office%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Ewps%255C%255C%255C%255C-office-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Xodo | `universal` | `morphe-patches` | `^xodo-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.xodo.pdf.reader%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Xodo%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Exodo-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Xrecorder | `universal` | `morphe-patches` | `^xrecorder-universal-morphe\-patches-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522videoeditor.videorecorder.screenrecorder%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Xrecorder%2520%2528morphe-patches%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Exrecorder-universal-morphe%255C%255C%255C%255C-patches-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Youtube | `universal` | `morphe` | `^youtube-universal-morphe-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.morphe.android.youtube%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Youtube%2520%2528morphe%252C%2520universal%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eyoutube-universal-morphe-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Youtube Music | `arm64-v8a` | `morphe` | `^youtube\-music-arm64\-v8a-morphe-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.morphe.android.apps.youtube.music%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Youtube%2520Music%2520%2528morphe%252C%2520arm64-v8a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eyoutube%255C%255C%255C%255C-music-arm64%255C%255C%255C%255C-v8a-morphe-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |
| Youtube Music | `armeabi-v7a` | `morphe` | `^youtube\-music-armeabi\-v7a-morphe-v.*\.apk$` | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522app.morphe.android.apps.youtube.music%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMacka323%252FMorphe-AutoBuilds%2522%252C%2522author%2522%253A%2522Macka323%2522%252C%2522name%2522%253A%2522Youtube%2520Music%2520%2528morphe%252C%2520armeabi-v7a%2529%2522%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522apkFilterRegEx%255C%2522%253A%255C%2522%255Eyoutube%255C%255C%255C%255C-music-armeabi%255C%255C%255C%255C-v7a-morphe-v.%252A%255C%255C%255C%255C.apk%2524%255C%2522%252C%255C%2522autoApkFilterByArch%255C%2522%253Afalse%252C%255C%2522useLatestAssetDateAsReleaseDate%255C%2522%253Atrue%252C%255C%2522releaseDateAsVersion%255C%2522%253Atrue%252C%255C%2522versionDetection%255C%2522%253Afalse%257D%2522%257D">Import</a> |

---

<details>
<summary><strong>⚡ At a Glance & Supported Apps</strong></summary>

## ⚡ At a Glance

> **Note:** This repository hosts **no downloadable files**. Builds are produced automatically every day at 06:00 UTC for personal use. See the [Disclaimer](#️-disclaimer--legal) below.

### 📱 Supported Apps & Architectures

The full list of supported apps lives in [`patch-config.json`](patch-config.json) (100 apps and growing). Each app can target `arm64-v8a`, `armeabi-v7a`, and/or `universal` builds, configured in [`arch-config.json`](arch-config.json).

*( Legend: ✅ = Available / ❌ = Not configured )*

</details>

<details>
<summary><strong>✨ Key Features</strong></summary>

## ✨ Key Features

This repository utilizes a robust Python-based pipeline to ensure high reliability and optimization.

* **Fully Automated:** GitHub Actions workflow executes daily at 06:00 UTC, requiring zero manual intervention.
* **Architecture Optimization:** Builds specific `arm64-v8a`, `armeabi-v7a`, and `universal` APKs to reduce file size and improve performance on target devices.
* **Multi-Source Strategy:** Intelligent fetching from APKMirror, APKPure, and Uptodown ensures high success rates even if one source is down. Uptodown downloads resolve through its mobile API, which is not behind the Turnstile challenge that now guards the website download flow.
* **Granular Build Control:** Simple text-based configuration allows for precise inclusion or exclusion of specific build options.
* **Smart Failover:** The system automatically switches download sources if a fetch attempt fails.
* **Auto-Signing:** All APKs are signed with a consistent public keystore, making them ready to install immediately.
* **Clean Release Cycle:** Previous releases are replaced rather than archived, preventing clutter and making it easy for external managers (like Orion) to track updates.

</details>

<details>
<summary><strong>🛠️ Repository Structure</strong></summary>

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

</details>

<details>
<summary><strong>⚙️ Configuration Guide</strong></summary>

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

</details>

<details>
<summary><strong>🚀 Local Build Instructions</strong></summary>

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

</details>

<details>
<summary><strong>🔄 GitHub Actions Workflows</strong></summary>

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

</details>

<details>
<summary><strong>🤝 Contributing</strong></summary>

## 🤝 Contributing

Contributions to improve the toolchain or add support for new apps are welcome.

1. **Fork** the repository.
2. **Create** a feature branch (`git checkout -b feature/new-app`).
3. **Test** your changes locally using the Python scripts.
4. **Commit** your changes (`git commit -m "Add support for new-app"`).
5. **Push** to the branch (`git push origin feature/new-app`).
6. **Open** a Pull Request.

</details>

<details>
<summary><strong>⚠️ Disclaimer & Legal</strong></summary>

## ⚠️ Disclaimer & Legal

> **Important:** This repository is a build-automation toolkit. It contains **no APK files, no binaries, and no copyrighted media** of any kind. Nothing here is a downloadable app.

* **No binaries hosted:** All build outputs are produced locally or in CI and are never committed to this repository.
* **Educational purpose:** The workflows and scripts are provided for educational and research purposes, to demonstrate automated Android build pipelines.
* **Affiliation:** This project is **not** affiliated with the Morphe Team or with any app publisher whose software it can process.
* **Your responsibility:** You are responsible for complying with the licenses and terms of service of the apps and build sources you choose to use. Do not redistribute builds in ways that violate those terms.
* **Use at your own risk:** Builds are generated automatically from third-party sources and may contain experimental features.
* **GmsCore:** Morphe's MicroG-RE is required for these non-root apps to function correctly.

</details>

---

<div align="center">

**If you found this project helpful, please consider giving it a ⭐ Star.**  
<br>
**Made with 💜 by RookieZ**

