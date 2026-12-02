# ATtiny84A-Programmieradapter (Aufdrück-Adapter für SOIC-14)

Lernprojekt für KiCad. Ausgelagert aus dem Projekt „Kfz-Spannungsanzeige“
(`c:\_Data\Programmieren\Platformio\Arduino_Servo`), dessen Platine einen
ATtiny84A-SSU trägt. Stand der Übergabe: 02.12.2026.

## Arbeitsweise (verbindlich)

- **Immer auf Deutsch antworten.** Code- und Dateikommentare auf Deutsch.
- **Schritt für Schritt:** Claude schlägt vor, der User gibt frei. Keine großen
  Schritte ungefragt.
- **Commits macht ausschließlich der User.** Git ist noch nicht initialisiert,
  das übernimmt der User (`git init`).
- **Lernprojekt:** Der User zeichnet Schaltplan und Platine **selbst in KiCad**.
  Claude erklärt jeden Schritt (Menüs, Tastenkürzel, Begriffe), prüft den Stand
  mit ERC/DRC über `kicad-cli` und gibt Rückmeldung. Claude erzeugt Schaltplan
  oder Platine nicht per Skript, außer der User wünscht es ausdrücklich.
- Bevor Claude KiCad-Dateien ändert: prüfen, ob KiCad sie offen hat (`*.lck`),
  sonst den User bitten, KiCad zu schließen.
- Dateien des Users (eigene SVG/PDF/TXT) nie überschreiben.
- Persönliche Daten des Users nicht an externe Dienste geben.

## Ziel

Fabrikneue oder ausgelötete **ATtiny84A im SOIC-14-Gehäuse programmieren,
bevor sie eingelötet werden.** Der Chip wird **nicht** aufgelötet, sondern auf
die Pads gelegt und angedrückt (Finger oder besser 3D-gedruckter Niederhalter).
Kein Entwicklungsboard.

### Kniffe für zuverlässigen Kontakt

- SOIC-14-Pads **ca. 1 mm länger** als der Standard-Footprint
  (eigener Footprint als Kopie von `Package_SO:SOIC-14_3.9x8.7mm_P1.27mm`).
- Pads **verzinnen** (dünn, flach), blankes Kupfer oxidiert.
- **Positionierrahmen** im Bestückungsdruck um die Chipkontur; zusätzlich ist
  ein **3D-gedruckter Rahmen** mit Aussparung für den Chip geplant (der User hat
  einen 3D-Drucker). Pin-1-Markierung deutlich.
- **Niederhalter** (gedruckter Deckel mit Stempel, Schrauben oder Scharnier) →
  Befestigungslöcher auf der Platine vorsehen.
- Programmieren und Prüfen dauert einige Sekunden; bricht der Kontakt ab, gibt
  es nur eine Fehlermeldung, nichts geht kaputt.

## Inhalt der Platine

| Teil | Wert | Anschluss / Bemerkung |
|---|---|---|
| U1 | ATtiny84A-SSU (SOIC-14) | **nur Pads**, Chip wird aufgedrückt |
| J1 | JST ZH 6-polig, RM 1,5, **stehend, SMD** | ISP, **gleiche Belegung wie J3 der Spannungsanzeige** (s. u.). Footprint `Connector_JST:JST_ZH_B6B-ZR-SM4-TF_1x06-1MP_P1.50mm_Vertical` (User gleicht Teilenummer B6B-ZR-SM4-TF mit seiner Buchse ab). Sitzt oben, wird immer bestückt |
| J2 | Stiftleiste 2×3, RM 2,54, **bedrahtet** | Standard-ISP (Atmel-Belegung), Programmer direkt ohne Adapterkabel. **Sitzt auf der Unterseite** (Footprint auf B.Cu-Seite spiegeln, Pinbelegung beachten!). Nur wenn die Verdrahtung ohne großen Aufwand geht, sonst weglassen |
| Y1 | Oszillator 8 MHz, 5 V, Qantek QX8 (DIL-8-Gehäuse, 4 Pins) | **fest eingelötet, Gehäuse auf der Unterseite**. Ausgang an **CLKI = PB0 (Pin 2)**, über Steckbrücke JP1 |
| JP1 | Steckbrücke (Jumper) 1×2, bedrahtet | trennt den Oszillator ab, wenn ein fremder Takt eingespeist wird |
| TP1 | Lötpad „CLK ext.“ | Takt von außen (z. B. von einem anderen ATtiny) an CLKI |
| C1 | 100 nF, 0805 | Abblockung VCC/GND, nah an U1 |
| R1 | 10 kΩ, 0805 | Pull-up RESET → VCC |
| D1 + R2 | LED + Vorwiderstand (z. B. 1 kΩ) | **Kontroll-LED Versorgung** (VCC → GND) |
| D2 + R3 | LED + Vorwiderstand (z. B. 1 kΩ) | **Blink-LED an PA7 (Pin 6)**, PA7 wird beim ISP nicht benutzt, stört also nicht. Testprogramm „Blink“ zeigt, dass der Chip läuft |
| H1, H2 | Befestigungslöcher **M3** (Bohrung 3,2 mm) | **zwei, diagonal** gegenüber; Befestigung der Platine im gedruckten Rahmen/Gehäuse. Nicht zu nah am Chip (Platz für Rahmen) |

LEDs und Widerstände hat der User vorrätig, Bauform **0805**.

Der **Niederhalter** wird vermutlich ebenfalls geschraubt; Ausführung noch
offen, wird beim 3D-Druck gelöst. Reihenfolge: **erst Schaltung und Platine**,
dann Rahmen/Niederhalter. Rund um die SOIC-Pads Platz freihalten.

### Warum der Oszillator nötig ist

Ein fabrikneuer ATtiny84A läuft mit internem Takt (8 MHz / CKDIV8 = 1 MHz)
und braucht keinen externen Takt. Sobald die **Fuses auf „externer Takt“**
stehen (so wie auf der Spannungsanzeige), lässt er sich **nur noch mit Takt an
CLKI programmieren**. Darum X1, und als Rettung TP1 + JP1 für einen fremden Takt.

### Programmer

**mySmartUSB light** (AVR-ISP), umschaltbar 3,3 V / 5 V → auf **5 V** stellen
(QX8 ist ein 5-V-Typ). Der Programmer versorgt den Adapter. Der User hat
außerdem ein Adapterkabel vom JST-ZH-Stecker auf den Standard-2×3-Wannenstecker.

## Pinbelegungen

### ATtiny84A, SOIC-14

| Pin | Funktion | Pin | Funktion |
|---|---|---|---|
| 1 | VCC | 14 | GND |
| 2 | PB0 / XTAL1 / **CLKI** | 13 | PA0 |
| 3 | PB1 / XTAL2 | 12 | PA1 |
| 4 | PB3 / **RESET** | 11 | PA2 |
| 5 | PB2 | 10 | PA3 |
| 6 | **PA7** (Blink-LED) | 9 | PA4 / **SCK** |
| 7 | PA6 / **MOSI** | 8 | PA5 / **MISO** |

### ISP-Buchse JST ZH 6-polig (wie J3 der Spannungsanzeige, final abgestimmt)

| Pin | Signal | Aderfarbe Kabel |
|---|---|---|
| 1 | VCC (5 V) | rot |
| 2 | GND | schwarz |
| 3 | MISO | grau |
| 4 | MOSI | gelb |
| 5 | SCK | grün |
| 6 | RESET | blau |

Beschriftung im Bestückungsdruck neben den Pins: `1 5V`, `GND`, `MISO`, `MOSI`,
`SCK`, `RST`. Der User hat auf der Spannungsanzeige die Reihenfolge einmal
**gespiegelt** korrigiert (5 V links, RESET rechts, von oben auf die Buchse
gesehen): genau prüfen und mit dem Kabel abgleichen.

### Standard-ISP 2×3 (Atmel), Draufsicht

```
MISO  1 ● ● 2  VCC
SCK   3 ● ● 4  MOSI
RST   5 ● ● 6  GND
```

### Oszillator Qantek QX8 (DIL-8-Raster, nur 4 Pins)

| Pin | Funktion |
|---|---|
| 1 | EN (an VCC legen) |
| 4 | GND |
| 5 | OUT |
| 8 | VCC (5 V) |

KiCad-Footprint: `Oscillator:Oscillator_DIP-8`.

## Fertigungsregeln (User ätzt selbst)

**Entscheidung für den Adapter: einseitige Platine, Kupfer nur oben (F.Cu).**
SMD-Teile (SOIC-Pads, J1, C, R, LEDs, TP1) sitzen oben auf dem Kupfer.
Bedrahtete Teile (X1, J2, JP1) werden **von unten gesteckt und oben gelötet**
(in KiCad auf die Unterseite gespiegelt, Pads trotzdem auf F.Cu). Kreuzungen
mit **Drahtbrücken**, keine Vias nötig. Die allgemeinen Regeln unten (vom
zweiseitigen Hauptprojekt) gelten sinngemäß.

- Abstand **0,3 mm**, Bahnen **0,4 mm**, Versorgung/GND **0,6 mm**
- Vias: Bohrung **0,8 mm**, Lötauge **Ø 2,0 mm**; Vias werden mit Draht
  durchkontaktiert → **keine Via in oder an SMD-Pads** (≥ 0,3 mm zum Padrand)
- Bauteilbohrungen 0,8 mm (dicke Drähte 1,0 mm), Lötaugen ≥ Ø 2,0 mm
- Bedrahtete Teile möglichst **auf der Gegenseite anlöten** (oben löten ist
  schwer); Drahtbrücken sind erlaubt
- Für den Adapter gilt besonders: Die SOIC-Pads müssen **frei zugänglich oben**
  liegen, nichts Hohes direkt daneben (Platz für Rahmen und Niederhalter)

## Fertigungsdateien (so hat der User sie beim Hauptprojekt bekommen)

Alles als **SVG im Maßstab 1:1**, schwarz auf weiß, jede Datei mit
**umschließendem Quadrat** und Zentrierkreuz zum deckungsgleichen Ausrichten
(Hauptprojekt: Platine Ø 46 mm in Quadrat 80 mm; hier passend zur Platine).
Ordner `fertigung/seitenrichtig/` und `fertigung/gespiegelt/`:

- `kupfer_oben` / `kupfer_unten`: Bohrstellen als **weißer Punkt Ø 0,8 mm**
  (selbst gesetzt, nicht die KiCad-Markierung); Befestigungslöcher mit
  schwarzem Ring Ø 2 mm und 0,8-mm-Zentrum zum Vorbohren
- `loetstopp_oben` / `loetstopp_unten`: per **Overheadfolie**, schwarz = kein
  Lack; **Vias freistellen** (KiCad deckt sie sonst ab)
- `beschriftung_oben` / `beschriftung_unten`: per **Tonertransfer** (→ Datei
  aus `gespiegelt/`), an den Pads ausgespart (`--subtract-soldermask`),
  Linien ≥ 0,25 mm, Texte ≥ 1,2 mm / 0,25 mm, **Polarität** (K an Dioden,
  + an Elkos, Pin-1-Punkt) deutlich
- `bohrplan_oben/_unten.svg`: Kupfer grau, **rot = Bauteilbohrungen
  (dicker Ring bei 1,0 mm), grün = Vias, blau = Befestigung/sonstige Löcher**,
  mit Legende (Anzahl × Durchmesser)
- `bestueckungsplan.svg`: A4, Ansicht oben und unten (2:1), Name und Wert,
  Polarität rot, darunter die **Stückliste**
- Gibt es mehrere Layout-Stände, braucht der User **jede Datei für jeden Stand**
  (Suffix, z. B. `_2.0`), Version in die Überschrift

## Werkzeuge und Kniffe

- **KiCad 10.0.3**, CLI: `C:\Program Files\KiCad\10.0\bin\kicad-cli.exe`,
  Python mit `pcbnew`: `C:\Program Files\KiCad\10.0\bin\python.exe`
- Prüfen: `kicad-cli sch erc`, `kicad-cli pcb drc --schematic-parity`
- SVG: `kicad-cli pcb export svg --mode-single --layers … --black-and-white
  --drill-shape-opt 0 [--mirror] [--subtract-soldermask]`;
  mit `--page-size-mode 1` entsprechen die SVG-Koordinaten den
  Platinenkoordinaten (gespiegelt: x' = Seitenbreite − x) → zum Zuschneiden
  `viewBox` setzen
- Vorschau rendern: Edge headless
  (`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe --headless
  --screenshot=… --user-data-dir=<frischer Ordner>`); klappt manchmal erst
  beim zweiten Versuch → neuen Profilordner nehmen
- Git Bash: Netznamen mit „/“ brauchen `MSYS_NO_PATHCONV=1`
- pcbnew-Python: `GetPosition()` liefert einen **Verweis**, keine Kopie →
  `VECTOR2I(p.x, p.y)` kopieren; Objekte nicht mit `is` vergleichen, sondern
  über `m_Uuid.AsString()`; `fp.Remove()` in Schleifen kann abstürzen →
  stattdessen `SetVisible(False)`

## Vorgeschlagener Ablauf

1. Programmer-Typ und LED-/Widerstandsbauform klären, ob JST ZH liegend vorhanden
2. KiCad-Projekt anlegen (User), Schaltplan zeichnen (User, Claude erklärt), ERC
3. Eigenen Footprint mit verlängerten SOIC-Pads anlegen (gemeinsam)
4. Footprints zuordnen, Platine: Umriss, Platzierung, Routing (User), DRC
5. Fertigungsdateien (s. o.), danach 3D-Rahmen/Niederhalter

## Aktueller Stand (02.12.2026, Pause)

- Schaltplan fertig, ERC 0 Fehler. Netzlabels MISO/MOSI/SCK/RST/CLK,
  unbenutzte Pins 3, 5, 10–13 mit Nicht-verbunden-Markierung.
- Eigener Footprint `ATtiny84_Adapter:SOIC-14_Aufdrueck` (Projektbibliothek
  `ATtiny84_Adapter.pretty`, eingetragen in `fp-lib-table`): Pads 2,95 × 0,6 mm
  bei x = ±2,975; Silk-Rahmen ±4,8 × ±5,8 (0,25), Pin-1-Punkt (−2,975/−5,0)
  r 0,4 gefüllt; Courtyard ±5,05 × ±6,05; REF bei (0/−7).
- Footprints zugeordnet (0805 HandSolder, JST B6B-ZR-SM4-TF, PinHeader 2x03
  und 1x02, TestPoint_Pad_D2.0mm, Oscillator_DIP-8), Platine aus Schaltplan
  aktualisiert (12 Bauteile).
- Netzklassen: Default 0,3/0,4, Power 0,3/0,6. **Offen:** Zuweisung `+5V` und
  `GND` stand noch auf Default → auf Power umstellen.
- **Nächster Schritt:** Grobplatzierung (U1 mit ~5 mm Freiraum, C1 über dem
  Chip zwischen Pin 1 und 14, Y1/J2/JP1 mit F auf die Unterseite, J1/J2 an den
  Rand), dann Umriss (Edge.Cuts) und Befestigungslöcher H1/H2 (noch nicht im
  Schaltplan; als `Mechanical:MountingHole` ergänzen oder nur auf der Platine).
- Lötaugen der bedrahteten Teile (1,6–1,7 mm) auf der Platine auf ≥ 2,0 mm
  vergrößern. Beschriftungstexte auf ≥ 1,2 mm Höhe bringen.
