<p align="center">
  <a href="https://github.com/susertux/fernweh"><img src="assets/fernweh-banner.svg" alt="Fernweh" width="560"></a>
</p>

## Fernweh — Reise-Countdown fürs Home-Screen-Widget

Android-App (Kotlin), die auf dem Homescreen den Countdown bis zur nächsten Reise anzeigt
(„Noch X Tage · HH:MM") — inklusive Abflugzeit und Hintergrundbild des Reiseziels.
100 % lokal: kein INTERNET-Permission, kein Tracking. [MIT-Lizenz](https://github.com/susertux/fernweh/blob/main/LICENSE).

<!-- Obtainium-Badge © ImranR98/Obtainium (GPL-3.0); zentrales Asset im App-Repo: susertux/fernweh/main/assets/obtainium-badge.png -->
<p align="center">
  <a href="https://github.com/susertux/fernweh/blob/main/LICENSE"><img src="https://img.shields.io/github/license/susertux/fernweh?label=MIT&color=orange" alt="MIT"></a>
  <a href="https://github.com/susertux/fernweh/releases/latest"><img src="https://img.shields.io/github/v/release/susertux/fernweh?label=Release&color=blue" alt="Release"></a>
  <a href="https://github.com/susertux/fernweh/releases/latest"><img src="https://img.shields.io/github/downloads/susertux/fernweh/total?label=APK&color=brightgreen" alt="APK Downloads"></a>
</p>

<p align="center">
  <a href="https://github.com/susertux/fernweh/releases/latest"><img src="https://raw.githubusercontent.com/susertux/fernweh/main/assets/github-release-badge.svg" alt="GitHub Release" height="80"></a>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/susertux/fernweh"><img src="https://raw.githubusercontent.com/susertux/fernweh/main/assets/obtainium-badge.png" alt="Get it on Obtainium" height="80"></a>
  <a href="https://fdroid.link/#https://fdroid.haustein.cc/repo?fingerprint=06B735F0299A2A6B66717B9D9BF39A2A0507904BA539F1474C2FFB4958706F36"><img src="https://raw.githubusercontent.com/susertux/fernweh/main/assets/fdroid-repo-badge.svg" alt="Add own F-Droid repo" height="80"></a>
</p>

- **Widget**: nächste Reise mit minutengenauem Countdown, eigenem Hintergrundbild pro Reise, Live-Update alle 30 s
- **Abflug-Erinnerung** als lokale Notification (konfigurierbar), alles in lokalen SharedPreferences — kein Cloud-Konto nötig
- **Reproducible Builds**: CI-Release und lokaler Build bit-identical verifiziert; signierte APKs bei jedem GitHub-Release

<p align="center">
  <a href="https://github.com/susertux/fernweh"><img src="https://raw.githubusercontent.com/susertux/fernweh/main/assets/store/screenshots/phone/01-list.png" width="250" alt="Fernweh Screenshot (Phone, Android 17)"></a>
</p>
- Updates automatisch via Obtainium (Button oben) oder über das **eigene F-Droid-Repo**
  `https://fdroid.haustein.cc/repo` — [Repo & Publish-Prozess](https://github.com/susertux/fernweh-fdroid)

👉 **[App-Repository: github.com/susertux/fernweh](https://github.com/susertux/fernweh)** — Doku, Releases, Source (FOSS-only: GitHub Releases + Obtainium + eigenes F-Droid-Repo, kein Play Store)

## Weitere Projekte

- **[haustein.cc](https://haustein.cc)** — persönliche Website (Hugo + Cloudflare Pages) mit interaktiver Leaflet/OpenStreetMap-Reise-Karte aus Immich-GPS-Daten; Security-Fokus (SSL Labs A+, MDN A+, security.txt, strikte CSP)
- Immich-Hilfstools (Places-Sync, Standort-Tags) und versionierte Backups (Home Assistant, Proxmox) — Details unten

## Wo du mich findest

- [haustein.cc](https://haustein.cc) · Mastodon [@susertux@norden.social](https://norden.social/@susertux) · E-Mail [github@haustein.cc](mailto:github@haustein.cc)

<details>
<summary>Persönliches &amp; Selfhosting (Hintergrund — zum Ausklappen)</summary>

- **haustein.cc** – zweisprachige Hugo-Website mit interaktiver Reise-Karte, generiert aus Immich-Fotodaten (GPS-EXIF); SSL Labs A+ (TLS 1.2/1.3 + PQC), MDN Observatory A+, security.txt, strikte CSP.
- **Immich Places Sync** – wöchentliche Synchronisation besuchter Orte aus der Immich-Instanz per Reverse-Geocoding (Nominatim/OSM); Abhängigkeiten hash-gesperrt, Lint via ruff in CI.
- **Immich Standort-Tags** – Python-Werkzeug zum Verwalten von Standort-Tags in Immich (88 Unit-Tests, CI-Matrix auf Python 3.14/3.15).
- **Home Assistant Backup** – versionskontrolliertes Backup der kompletten HA-Konfiguration.
- **Hardware-Info-Backup** – automatisiertes Backup von Proxmox-VE-Hardware-/Systeminfos mit Drift-Erkennung.

Schwerpunkte: Selfhosting &amp; Homelab (Proxmox VE, Home Assistant, Immich), Python-Automatisierung
(Fotodaten/Geocoding), statische Websites (Hugo + Cloudflare Pages), Web-Sicherheit (CSP, TLS/PQC),
OpenStreetMap/Leaflet-Karten — und jetzt Android/Kotlin mit Fernweh.

Die Arbeits-Repositories sind privat; diese README ist die öffentliche Zusammenfassung.

</details>
