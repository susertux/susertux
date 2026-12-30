<p align="center">
  <a href="https://github.com/susertux/fernweh"><img src="assets/fernweh-banner.svg" alt="Fernweh" width="560"></a>
</p>

## Fernweh — Reise-Countdown fürs Home-Screen-Widget

Android-App (Kotlin), die auf dem Homescreen den Countdown bis zur nächsten Reise anzeigt
(„Noch X Tage · HH:MM") — inklusive Abflugzeit und Hintergrundbild des Reiseziels.
100 % lokal: kein INTERNET-Permission, kein Tracking. [Apache-2.0-Lizenz](https://github.com/susertux/fernweh/blob/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/LICENSE) — das betrifft die externe Fernweh-App am gepinnten Commit, nicht dieses Profil-Repo; ältere App-Tags und Releases bleiben unter ihren bisherigen Lizenzen.

<p align="center">
  <a href="https://github.com/susertux/fernweh/blob/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/LICENSE"><img src="https://raw.githubusercontent.com/susertux/fernweh/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/assets/badge-license.svg" alt="Lizenz: Apache-2.0" height="80"></a>&nbsp;&nbsp;
  <a href="https://github.com/susertux/fernweh/releases/latest"><img src="https://raw.githubusercontent.com/susertux/fernweh/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/assets/badge-release.svg" alt="Release: v2.0.2" height="80"></a>&nbsp;&nbsp;
  <a href="https://github.com/susertux/fernweh/releases/latest"><img src="https://raw.githubusercontent.com/susertux/fernweh/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/assets/badge-artifacts.svg" alt="Artefakte: APK und AAB" height="80"></a>
</p>

<p align="center">
  <a href="https://github.com/susertux/fernweh/releases/latest"><img src="https://raw.githubusercontent.com/susertux/fernweh/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/assets/badge-github.svg" alt="Download from GitHub Releases" height="80"></a>&nbsp;&nbsp;
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/susertux/fernweh"><img src="https://raw.githubusercontent.com/susertux/fernweh/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/assets/badge-obtainium.svg" alt="Fernweh mit Obtainium hinzufügen" height="80"></a>&nbsp;&nbsp;
  <a href="https://fdroid.link/#https://fdroid.haustein.cc/repo?fingerprint=06B735F0299A2A6B66717B9D9BF39A2A0507904BA539F1474C2FFB4958706F36"><img src="https://raw.githubusercontent.com/susertux/fernweh/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/assets/badge-fdroid.svg" alt="Eigenes F-Droid-Repo hinzufügen" height="80"></a>
</p>

- **Widget**: nächste Reise mit minutengenauem Countdown, eigenem Hintergrundbild pro Reise, Live-Update alle 30 s
- **Abflug-Erinnerung** als lokale Notification (konfigurierbar), alles in lokalen SharedPreferences — kein Cloud-Konto nötig
- **Reproducible Builds**: CI-Release und lokaler Build bit-identical verifiziert; signierte APKs bei jedem GitHub-Release

<p align="center">
  <a href="https://github.com/susertux/fernweh"><img src="https://raw.githubusercontent.com/susertux/fernweh/2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461/assets/store/screenshots/phone/01-list.png" width="250" alt="Fernweh Screenshot (Phone, Android 17)"></a>
</p>
- Updates automatisch via Obtainium (Button oben) oder über das **eigene F-Droid-Repo**
  `https://fdroid.haustein.cc/repo` — [Repo & Publish-Prozess](https://github.com/susertux/fernweh-fdroid)

👉 **[App-Repository: github.com/susertux/fernweh](https://github.com/susertux/fernweh)** — Doku, Releases, Source (FOSS-only: GitHub Releases + Obtainium + eigenes F-Droid-Repo, kein Play Store)

## Lizenz

Eigene Inhalte dieses Profil-Repos (README-Text sowie Hintergrund, Verlauf,
Texte und Anordnung in `assets/fernweh-banner.svg` und `assets/fernweh-icon.svg`)
stehen unter [Apache-2.0](LICENSE); Details und die Abgrenzung zu Drittmaterial
stehen in [NOTICE](NOTICE). Ältere Tags und Releases bleiben unter ihren
bisherigen Lizenzen.

Drittmaterial: Die in beiden SVGs eingebetteten Pfaddaten des
Material-Design-Icons „send“ stammen aus
[google/material-design-icons](https://github.com/google/material-design-icons),
Commit `10ecc14790612ca8fd164e3f4ffe9c16fc50d5b7`, und stehen unter Apache-2.0;
sie bleiben Drittmaterial und werden nicht umlizenziert. Lizenzvolltext:
[licenses/material-design-icons-Apache-2.0.txt](licenses/material-design-icons-Apache-2.0.txt).

Externe Verweise: Die Fernweh-Badges und der Screenshot oben werden aus dem
separaten Repo [susertux/fernweh](https://github.com/susertux/fernweh) geladen
und sind auf Commit `2b8afa7dfb9e8cd3ea01b724a166e5bc5f12b461` gepinnt. Es gilt
die Lizenz des App-Repos (am Pin-Stand Apache-2.0), nicht die dieses Profils.
Ältere App-Tags und Releases bleiben unter ihren bisherigen Lizenzen.

## Weitere Projekte

- **[haustein.cc](https://haustein.cc)** — persönliche Website (Hugo + Cloudflare Pages) mit interaktiver Leaflet/OpenStreetMap-Reise-Karte aus Immich-GPS-Daten; Security-Fokus (SSL Labs A+, MDN A+, security.txt, strikte CSP)
- Immich Places Sync und versionierte Home-Assistant-Backups — Details unten

## Wo du mich findest

- [haustein.cc](https://haustein.cc) · Mastodon [@susertux@norden.social](https://norden.social/@susertux) · E-Mail [github@haustein.cc](mailto:github@haustein.cc)

<details>
<summary>Persönliches &amp; Selfhosting (Hintergrund — zum Ausklappen)</summary>

- **haustein.cc** – zweisprachige Hugo-Website mit interaktiver Reise-Karte, generiert aus Immich-Fotodaten (GPS-EXIF); SSL Labs A+ (TLS 1.2/1.3 + PQC), MDN Observatory A+, security.txt, strikte CSP.
- **Immich Places Sync** – wöchentliche Synchronisation besuchter Orte aus der Immich-Instanz per Reverse-Geocoding (Nominatim/OSM); Abhängigkeiten hash-gesperrt, Lint via ruff in CI.
- **Home Assistant Backup** – versionskontrolliertes Backup der kompletten HA-Konfiguration.

Schwerpunkte: Selfhosting &amp; Homelab (Proxmox VE, Home Assistant, Immich), Python-Automatisierung
(Fotodaten/Geocoding), statische Websites (Hugo + Cloudflare Pages), Web-Sicherheit (CSP, TLS/PQC),
OpenStreetMap/Leaflet-Karten — und jetzt Android/Kotlin mit Fernweh.

Die Arbeits-Repositories sind privat; diese README ist die öffentliche Zusammenfassung.

</details>
