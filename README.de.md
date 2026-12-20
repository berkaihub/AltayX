# AltayX

Ein dunkler Glas-Desktop für Windows 11: Dock, Menüleiste, Launcher, Widgets und mehr, auf deinem normalen Windows.

**Nur Windows 11.** Windows 10 wird nicht unterstützt.

**Für immer kostenlos. Keine Werbung. Kein Konto. Keine Telemetrie.**

[**AltayX-Setup.exe herunterladen**](https://github.com/berkaihub/AltayX/raw/main/AltayX-Setup.exe) · [English](README.md) · [Türkçe](README.tr.md)

![AltayX Desktop](screenshots/hero.png)

> [!WARNING]
> **Nutzung auf eigene Gefahr.** AltayX ist eine frühe Version. Es verändert Aussehen und Verhalten deines Desktops (zum Beispiel kann es die Taskleiste ausblenden). Für dein System und deine Daten bist du selbst verantwortlich. Sichere vorher deine Daten. Es gibt keine Garantie und keinen zugesicherten Support. Lies vor der Installation die [Notausgänge](#notausgänge).

## Voraussetzungen

- **Nur Windows 11**, 64 Bit. Windows 10 wird nicht unterstützt.
- Keine Administratorrechte nötig

## Installation

1. `AltayX-Setup.exe` über [diesen Link](https://github.com/berkaihub/AltayX/raw/main/AltayX-Setup.exe) herunterladen.
2. Doppelklicken.
3. Windows meldet eventuell „Der Computer wurde durch Windows geschützt“, weil die Datei **nicht signiert** ist. **Weitere Informationen**, dann **Trotzdem ausführen**, nur wenn du sie von dieser Seite hast.
4. Sprache wählen (English, Deutsch, Türkçe oder wie Windows), **Install** klicken.
5. AltayX über das Startmenü starten.

Installiert wird nur für dein Benutzerkonto nach `%LOCALAPPDATA%\Programs\AltayX`. Autostart bleibt aus, bis du ihn in den Einstellungen einschaltest. Die Windows-Shell wird nicht ersetzt. Vor der Installation werden Taskleiste, Autostart und Eingabe-Einstellungen nach `%LOCALAPPDATA%\AltayX-Sicherung` gesichert.

## Notausgänge

Von oben nach unten probieren.

| Lage | Das hilft |
|---|---|
| Normal beenden | Menü ganz links in der Menüleiste, **AltayX beenden** |
| Das Dock stört | `Strg` + `Alt` + `Umschalt` + `D` blendet es aus und ein |
| AltayX reagiert nicht | `Strg` + `Umschalt` + `Esc`, im Task-Manager **AltayX** wählen, **Task beenden** |
| Taskleiste, Lautstärken oder Minimier-Animation bleiben verstellt | `Win` + `R`, Befehl **Zurückstellen** unten ausführen |
| AltayX startet, ist aber kaputt | Beenden, dann Befehl **Zurücksetzen** ausführen |
| Nichts hilft | `Strg` + `Alt` + `Entf`, **Abmelden**. Danach deinstallieren |

Zurückstellen (stellt Windows wieder her und beendet sich, ohne Oberfläche):

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --restore
```

Zurücksetzen (löscht die AltayX-Einstellungen und den Autostart-Eintrag, startet frisch):

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --reset
```

Beenden per Befehl:

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --quit
```

## Deinstallation

Windows **Einstellungen → Apps → Installierte Apps → AltayX → Deinstallieren**. AltayX wird beendet, die Windows-Einstellungen werden wiederhergestellt, Programmordner und Verknüpfung entfernt. Deine AltayX-Einstellungen bleiben in `%LOCALAPPDATA%\AltayX`; lösch den Ordner, wenn nichts bleiben soll.

## Funktionen

**39 Widgets** zur Auswahl, zum Beispiel Kalender, Uhr, Systemlast, Fokus-Timer, Notizblock, Aufgaben, Speicher, Netzwerk-Tempo, Weltzeit, Rechner, Farbpipette, Gewohnheiten, Pausenerinnerung und ein Klang-Visualizer. Du schaltest nur ein, was du willst, und platzierst es frei auf dem Desktop.

![Auswahl an AltayX-Widgets](screenshots/promo.png)

- **Dock** mit Vergrößerung, mehreren Stilen, automatischem Ausblenden, laufenden Programmen, Dateien, Downloads und Papierkorb
- **Notch** oben am Bildschirm mit Mediensteuerung und Audio-Visualizer
- **Menüleiste** mit Ton, Netzwerk, Akku, Mitteilungen, Kalender und Suche
- **Launcher** für deine installierten Programme mit Suche und Kategorien
- **Suche** mit eingebautem Rechner
- **Desktop** mit Hintergrundbildern, Farbschemata, dunklem und hellem Modus sowie einem **OLED-Modus** mit tiefem Schwarz und klaren Farben
- **Kalender** mit eigenen Terminen und Erinnerungen (lokal gespeichert, kein Abgleich mit Outlook oder Handy; Erinnerungen nur, solange AltayX läuft)
- **Mitteilungszentrale**, die Windows-Mitteilungen zeigt
- **Fensterübersicht** und Fensteranordnung
- **Fokusmodus**, der alles außer deiner aktuellen Arbeit abdunkelt
- **Dateifenster** mit Vorschau und Umbenennen mehrerer Dateien
- **Text vom Bildschirm** (OCR) aus einem gewählten Bereich
- **Sprachen:** Englisch, Deutsch, Türkisch



Alles läuft auf deinem PC. Einige freiwillige Widgets (Wetter, Nachrichten, Aktien, Krypto, Wechselkurse, Fußball, Strompreis) holen Daten von öffentlichen Diensten im Internet. Sie sind aus, bis du sie einschaltest. Die optionalen KI-Knöpfe brauchen die jeweiligen Programme, die du selbst installierst.

### In Bewegung

![Dock-Vergrößerung](screenshots/dock.gif)

Das Dock vergrößert das Symbol unter deiner Maus und zeigt seinen Namen.

![Notch mit Mediensteuerung](screenshots/notch-open.png)

Die Notch oben am Bildschirm zeigt, was gerade läuft. Sie klappt auf mit Wiedergabetasten, Lautstärke und einem Audio-Visualizer.

![Normal und OLED-Modus nebeneinander](screenshots/oled-split.png)

Der **OLED-Modus** macht fast Schwarzes zu reinem Schwarz und die Farben etwas kräftiger. Du findest ihn in den Einstellungen unter „Farbprofil". Ein Bildschirmfoto kann diesen Bildschirmfilter nicht aufnehmen, darum zeigt die rechte Hälfte dasselbe Bild mit der echten Farbmatrix des Profils.

### Mediensteuerung

AltayX sendet dieselben Befehle wie die Medientasten. Meldet der Browser keine Wiedergabe mehr, holt Play das YouTube-Fenster nach vorn, drückt dort die Abspieltaste und minimiert es wieder. Der YouTube-Tab muss der sichtbare Tab sein.

## Tastenkürzel

| Tasten | Wirkung |
|---|---|
| `Win` | Launcher (abschaltbar) |
| `Alt` + `Leertaste` | Suche |
| `Strg` + `Alt` + `D` | Dock mit der Tastatur bedienen |
| `Strg` + `Alt` + `Umschalt` + `D` | Dock ein oder aus |
| `Strg` + `Alt` + `↑` | Fensterübersicht |
| `Strg` + `Alt` + `←` / `→` | Fenster auf linke / rechte Hälfte |
| `Strg` + `Alt` + `↓` / `Enter` | Zentrieren / Füllen |
| `Strg` + `Alt` + `U` `I` `J` `K` | Fenster in ein Viertel |
| `Strg` + `Alt` + `Umschalt` + `3` / `4` / `5` | Bildschirmfoto: alles / Bereich / Fenster |
| `Strg` + `Alt` + `Umschalt` + `F` | Fokusmodus |

Belegt ein anderes Programm ein Kürzel, passiert nichts.

## Preis und Bedingungen

AltayX kostet nichts und bleibt kostenlos. Keine Werbung, keine Bezahlversion, keine Käufe. Siehe [LICENSE.txt](LICENSE.txt) und [Hinweise zu Drittanbietern](THIRD-PARTY.md).

AltayX ist ein unabhängiges Projekt ohne Verbindung zu Microsoft, Apple oder anderen Firmen. Namen und Symbole anderer Programme in den Bildern gehören ihren Inhabern.
