<p align="center">
  <img src="docs/assets/flick-icon.png" width="72" alt="Flick App-Symbol" />
</p>
<p align="center">
  <img src="docs/assets/flick-hero.svg" alt="Flick – Deine besten Momente. Ein Tastendruck." />
</p>

# Flick

**Dein Replay-Recorder für Windows.** Speichere die entscheidenden Sekunden, nachdem etwas passiert ist, anstatt eine Aufnahme vorher starten zu müssen. Flick verbindet einen fortlaufenden Replay-Puffer mit einer lokalen Clip-Bibliothek, einem Editor und einer ressourcenschonenden optionalen Galerie.

<p align="center"><a href="https://github.com/yousefayat732-prog/ClutchClip/releases/download/v3.0.7/Flick_3.0.7_x64-setup.exe"><img src="docs/assets/download-windows.svg" alt="Flick 3.0.7 für Windows x64 herunterladen" width="430" /></a></p>
<p align="center"><a href="https://github.com/yousefayat732-prog/ClutchClip/releases/latest">Neueste Version</a> · <a href="https://github.com/yousefayat732-prog/ClutchClip/releases/tag/v3.0.7">Versionshinweise 3.0.7</a> · <a href="https://github.com/yousefayat732-prog/ClutchClip/releases/download/v3.0.7/SHA256SUMS.txt">SHA-256-Prüfsummen</a></p>

> **English:** Flick is a Windows replay recorder with configurable clipping, hardware-assisted video encoding, local clip management, separate audio tracks when available, and an optional native gallery. [Download the latest stable release](https://github.com/yousefayat732-prog/ClutchClip/releases/latest).

## Warum Flick?

| Funktion | Was sie dir bringt |
| :--- | :--- |
| **Replay-Puffer** | Deine letzten Spielmomente sind nach der Aufnahmefreigabe bereits im Puffer. Speichere sie per Hotkey, auch wenn du vorher nicht wusstest, dass etwas Besonderes passiert. |
| **SSD-Replay** | Ein gleitender Replay-Puffer kann auf einer lokalen SSD abgelegt werden. Lange Clips geben der laufenden Aufnahme Vorrang, statt die Aufnahme unnötig zu blockieren. |
| **Hardware-Encoding** | Die Videoaufnahme nutzt auf unterstützten Systemen einen Hardware-Encoder. Auflösung, Bildrate und Qualität lassen sich an dein System anpassen. |
| **Getrennte Tonquellen** | Mikrofon, Discord, Musik und Spiel-/Systemton individuell bearbeiten, sofern die gewählte Aufnahmekonfiguration diese getrennt erfasst. Der verfügbare Mix bleibt im Player hörbar. |
| **Eigene Clip-Bibliothek** | Clips ansehen, suchen, organisieren und im Editor kürzen. Export für den eigenen Gebrauch oder fürs Teilen, einschließlich Discord-Optionen. |
| **Native Galerie (Beta)** | Eine alternative, leichtere Clip-Galerie. Den vollständigen Player und Editor öffnest du weiterhin bei Bedarf. |
| **Tray-Modus** | Die Hauptoberfläche schließen, ohne Flick absichtlich vollständig zu beenden. Die Aufnahme kann im Hintergrund weiterlaufen. |

## So funktioniert's

![Funktionsillustration: Spielen, Moment speichern, Clip bearbeiten](docs/assets/flick-workflow.svg)

1. Installiere Flick, öffne die App und erteile die gewünschte Aufnahmefreigabe.
2. Wähle Auflösung, Bildrate, Clip-Länge, Audioquellen und Speicherort. Für längere Replay-Zeiten steht ein SSD-Modus zur Verfügung.
3. Spiele wie gewohnt. Drücke **F10**, um den gerade vergangenen Moment als Clip zu speichern.
4. Öffne deine Clip-Bibliothek, prüfe das Ergebnis und bearbeite oder exportiere es bei Bedarf.

### Standard-Tastenkürzel

| Taste | Aktion |
| :--- | :--- |
| `F10` | Kurzen Clip speichern |
| `Shift` + `F10` | Langen Clip speichern |
| `F8` | Mikrofon-Funktion |
| `F9` | Clutch-Fokusmodus |
| `Alt` + `F7` | Audioausgabe wechseln |

Die Kürzel lassen sich in Flick anpassen. Aufnahme und verfügbare Audiofunktionen hängen von deiner Freigabe und Konfiguration ab.

## Performance & Aufnahmestabilität

Flick 3.0.7 priorisiert die laufende Aufnahme beim Speichern langer SSD-Replays. Die folgende Messung wurde mit dem gepackten Programm auf einem Windows-Testrechner durchgeführt.

![Gemessener RAM-Verbrauch der WebView-Galerie und der optionalen nativen GPUI-Galerie](docs/assets/flick-ram-compare.svg)

**Auf der getesteten NVIDIA GTX 1070 Ti:**

| Prüfung | Beobachtung |
| :--- | :--- |
| 1080p120 · 35 und 50 Mbit/s Aufnahmeeinstellung | Je 400 Sekunden Hardware-Aufnahmetest, insgesamt **96.000 von 96.000 Frames** und keine festgestellte Pufferlücke |
| Replay-Speicherung | 12 Testclips während der Aufnahmetests gespeichert, einschließlich zweier 300,016-Sekunden-Clips |
| Video- und Audioprüfung | Alle 12 erzeugten Testclips vollständig dekodiert; exakte Bildfolge und 4 dekodierbare Audiospuren |
| Native Galerie (Beta) | Rund 133–142 MiB statt 434–440 MiB aggregiertem Working Set der normalen Galerie, Aufnahme deaktiviert |
| Tray ohne aktive Aufnahme | Rund 26–27 MiB Working Set im isolierten Test |
| Update-Verifikation | Paket, Tauri-Updater-Signatur und öffentlicher Update-Endpunkt von v3.0.7 erfolgreich geprüft |

**Einordnung:** Die Aufnahmetests verwendeten künstliche Testbilder und keine echte Spielszene. Die RAM-Messungen vergleichen die jeweiligen isolierten Prozessbäume, Shared-Memory-Seiten können mehrfach gezählt sein. Sie sind keine Garantie für identischen Speicherbedarf auf jedem PC, konstante 120 FPS im Spiel oder absolute Ununterbrochenheit bei Geräteausfällen. Gewählte Auflösung, Bitrate, Display-Bildrate, Grafiktreiber und verfügbare SSD-Kapazität beeinflussen das Ergebnis.

## Installation & Updates

- **Windows x64:** Lade den `Flick_*_x64-setup.exe`-Installer aus dem entsprechenden [GitHub-Release](https://github.com/yousefayat732-prog/ClutchClip/releases/latest) und führe ihn aus.
- Für die vollständige Oberfläche wird die Microsoft WebView2 Runtime benötigt. Hardware-Encoding und die gewünschte Auflösung/Bildrate müssen vom Rechner unterstützt werden.
- Für den SSD-Replay-Modus wird ausreichend freier, lokaler SSD-Speicher benötigt. Wähle Speicherkontingent und Aufnahmeprofil passend zur Hardware.
- Aktualisierungen werden über den eingebauten Updater erkannt und kryptografisch geprüft. Die Updater-Signatur ist nicht dasselbe wie eine Windows-Authenticode-Signatur.
- Die konkrete Mindesthardware ist nicht abschließend benchmarkgetestet. Die veröffentlichten Messwerte beziehen sich nur auf die oben genannte Testkonfiguration.

## Datenschutz & Kontrolle

Flick startet die Aufnahme nach deiner Freigabe und entsprechend deinen gewählten Bildschirm-, Audio- und Datenschutzeinstellungen. Clips werden lokal gespeichert. Du entscheidest, ob und wie du sie teilst. Geschützte Inhalte und nicht verfügbare Aufnahmequellen können den Replay-Verlauf begrenzen. Prüfe deshalb deine Aufnahme-, Audio- und Ausschlusseinstellungen vor der ersten Nutzung.

## Downloads & Hinweise

Die aktuelle Veröffentlichung stellt den Windows-Installer, dessen Tauri-Signatur, die Updater-Metadaten und die erforderlichen Lizenzhinweise bereit. Dieses Repository ist die offizielle Download- und Update-Seite für Flick; es ist **keine Veröffentlichung des vollständigen App-Quellcodes**. Die bestehende technische Repository-Adresse bleibt für den Update-Kanal erhalten.

- [Aktuellste stabile Version](https://github.com/yousefayat732-prog/ClutchClip/releases/latest)
- [Alle veröffentlichten Versionen](https://github.com/yousefayat732-prog/ClutchClip/releases)
- [Third-Party-Notices (3.0.7)](https://github.com/yousefayat732-prog/ClutchClip/releases/download/v3.0.7/ClutchClip_Third_Party_Notices.txt)
- [GPUI Third-Party-Notices (3.0.7)](https://github.com/yousefayat732-prog/ClutchClip/releases/download/v3.0.7/GPUI_THIRD_PARTY_NOTICES.txt)
- [MPL-Drittanbieter-Quellarchive (3.0.7)](https://github.com/yousefayat732-prog/ClutchClip/releases/download/v3.0.7/ClutchClip_MPL_ThirdParty_Source.zip)
- [FFmpeg-Komponentenhinweise (3.0.7)](https://github.com/yousefayat732-prog/ClutchClip/releases/download/v3.0.7/FFmpeg-DEPENDENCY.txt)

Die Funktionsgrafiken auf dieser Seite sind bewusst schematische Illustrationen, keine nachgebauten App-Screenshots. Die RAM-Grafik verwendet die oben ausgewiesenen Messwerte.

<p align="center"><strong>Flick</strong> · Capture the moment.</p>
