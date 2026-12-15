# Speedtest (iOS/iPadOS)

Native SwiftUI-App (iOS 17+, ohne Fremdbibliotheken), die die Internetgeschwindigkeit über die öffentlichen Messendpunkte von Cloudflare misst. Die Messlogik ist eine Swift-Portierung von [cloudflare/speedtest](https://github.com/cloudflare/speedtest) (MIT).

Bundle-ID: `de.oehme.Speedtest`

## Funktionen

- **Latenz und Jitter:** 20 kleine Requests (`__down?bytes=0`). Die Latenz ist der Median, der Jitter die mittlere Differenz aufeinanderfolgender Werte. Die Server-Bearbeitungszeit aus `Server-Timing` wird abgezogen.
- **Download und Upload:** gestaffelte Größen (10 kB, 100 kB, 1 MB, 10 MB, 25 MB) mit je 4 parallelen Streams auf `t0`–`t3.speed.cloudflare.com`. Das Ergebnis ist das 90. Perzentil, die Aufwärmrunde zählt nicht mit. Ist die Leitung ausgelastet (Batch > 1 s), werden größere Stufen übersprungen. Uploads verwenden Zufallsbytes.
- **Latenz und Jitter unter Last:** Während Download und Upload läuft alle 400 ms ein Ping auf einer eigenen Verbindung.
- **Fortschrittsleiste:** ein Pfeil pro Ping bzw. Batch (Latenz blau, Download orange, Upload lila), mit Restzeit bis zum Zeitlimit.
- **Details:** Netzwerkqualität (Streaming, Gaming, Videoanrufe), Verlaufsgraphen, Box-Diagramme je Dateigröße, Latenzverteilung, Karte mit Serverstandort, Anbieter/ASN, IP-Adresse und IPv4/IPv6.
- **Datensparmodus:** höchstens ca. 30 MB statt bis ca. 200 MB. Er schaltet sich automatisch ein bei Mobilfunk, Hotspot oder aktivem iOS-Datensparmodus und lässt sich jederzeit von Hand umschalten.
- **Auch für sehr langsame Leitungen (bis ca. 0,05 Mbit/s):** Die Staffelung beginnt mit 4 × 10 kB. Vor jedem Batch prüft die App, ob er laut bisheriger Messung noch ins Zeitlimit passt. Pings unter Last werden bei wenig Bandbreite seltener gesendet (max. ~3 % der Leitung). HTTP-Header werden mitgezählt, Verbindungen zu t0–t3 schon in der Latenzphase aufgebaut, und Anbieter- und Standortinfos erst nach dem Test geladen. Höchstens 30 s pro Phase (gesamt max. ca. 90 s), 20 s Leerlauf-Timeout pro Request. Mit gedrosselter Verbindung getestet: bei 0,1 bzw. 0,05 Mbit/s misst die App ca. 0,09 bzw. 0,045–0,048 Mbit/s. Die Differenz entsteht durch TCP/TLS-Overhead und Latenz, die Werte sind Nutzdatenrate.
- **Optional HTTP/3** über `h3.speed.cloudflare.com`.
- Kein Paketverlust-Test (dafür wäre ein TURN-Server nötig). Die Qualitätsbewertung nimmt 0 % Paketverlust an.

## IPA über GitHub Actions bauen (ohne Mac)

1. Lege auf GitHub ein neues Repository an. Ein öffentliches Repository hat unbegrenzte Actions-Minuten. Bei einem privaten zählen macOS-Minuten zehnfach, im Gratis-Kontingent reicht das für einige Builds im Monat.
2. Lade den **Inhalt** des Ordners `Speedtest` hoch, also `Speedtest.xcodeproj`, `Speedtest/`, `SpeedtestTests/`, `scripts/` und `.github/`.
   - Im Browser: „Add file“ → „Upload files“ und die Ordner hineinziehen. Achte darauf, dass `.github/workflows/build.yml` mit hochgeladen wird. Versteckte Ordner werden beim Ziehen manchmal ausgelassen. Notfalls die Datei über „Add file“ → „Create new file“ unter genau diesem Pfad anlegen.
   - Oder per Terminal: `git init && git add . && git commit -m "Speedtest" && git branch -M main && git remote add origin <URL> && git push -u origin main`
3. Im Tab **Actions** startet „Build & Test“ automatisch: erst die Unit-Tests im Simulator, dann der IPA-Build (ca. 5–10 Minuten).
4. Wenn der Lauf grün ist: Lauf öffnen, unten bei **Artifacts** `Speedtest-unsigned-ipa` herunterladen und entpacken. Darin liegt `Speedtest-unsigned.ipa`.

Schlägt der Lauf fehl, steht der Fehler im jeweiligen Schritt. Den Log-Ausschnitt kannst du mir einfach schicken.

## IPA auf iPhone/iPad installieren

Die IPA ist **unsigniert** und muss vor der Installation signiert werden, z. B. mit
- **Sideloadly** (Windows/Mac): iPhone per Kabel anschließen, IPA hineinziehen, mit der Apple-ID anmelden und „Start“ wählen.
- **AltStore** (Windows/Mac): AltServer installieren, dann die IPA über AltStore auf dem iPhone öffnen.

Danach auf dem iPhone:
1. Unter *Einstellungen → Allgemein → VPN & Geräteverwaltung* dem Entwicklerprofil vertrauen.
2. Unter *Einstellungen → Datenschutz & Sicherheit → Entwicklermodus* den Modus aktivieren (Neustart nötig).

Mit einer kostenlosen Apple-ID läuft die Signatur nach 7 Tagen ab. AltStore und Sideloadly können sie erneuern.

## Alternativ: direkt mit Xcode (Mac)

1. `Speedtest.xcodeproj` in Xcode 15 oder neuer öffnen.
2. Target *Speedtest* → *Signing & Capabilities* → bei *Team* deine Apple-ID wählen. Ist die Bundle-ID schon vergeben, ändere sie, z. B. in `de.deinname.Speedtest`.
3. iPhone anschließen, oben als Ziel wählen und ⌘R drücken.
4. Unit-Tests mit ⌘U, oder `bash scripts/test.sh`. Eine IPA erzeugt `bash scripts/build_ipa.sh`.

## Aufbau

```
Speedtest/
  SpeedtestApp.swift          App-Einstieg (startet sofort, keine Website)
  Engine/                     Messlogik, ohne UI-Abhängigkeiten
    SpeedTestEngine.swift     ObservableObject: Phasen, Live-Werte, Ablauf, Abbruch
    TransferClient.swift      URLSession (ephemeral, kein Cache), Delegate-Zeitmessung
    SpeedStats.swift          Median, Perzentil, Jitter, Durchsatz, Batch-Auswertung
    ServerTiming.swift        Parser für den Server-Timing-Header
    TestProfile.swift         Größenstaffelung, Limits, Endpunkte
    MeasurementSteps.swift    Plan für die Fortschrittsleiste
    QualityScore.swift        Netzwerkqualität (AIM) nach Cloudflare
    ConnectionInfo.swift      Anbieter, IP, Server-Standort (/meta, /locations, /cdn-cgi/trace)
    SpeedTestError.swift      Verständliche Fehlermeldungen
    NetworkMonitor.swift      WLAN/Mobilfunk/Hotspot/offline (NWPathMonitor)
  UI/                         SwiftUI-Ansichten (Tacho, Fortschrittsleiste, Karten, Details)
  Resources/de.lproj/Localizable.strings
SpeedtestTests/               Unit-Tests für Berechnungen, Parser, Profile, Zeitlimits
scripts/                      test.sh, build_ipa.sh
.github/workflows/build.yml   CI: Tests + unsignierte IPA
```
