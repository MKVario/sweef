# Sweef – Soaring-Vario (Projektgedächtnis für Claude Code)

Stand: 29.12.2026 · Firmware **2.10.47** · App **1.0.33** · Release `v2.10.47-app33`

## Wer, was, wofür
- **Mathias** (GitHub `MKVario`): Elektrotechniker, Servicetechniker. Löten ist seine Stärke. **Er programmiert nicht selbst.** Code, Builds und Releases macht Claude.
- **Immer auf Deutsch antworten**, kurz und konkret. Downloads immer mit **vollständigem Link/Pfad**.
- **Sweef** ist ein kleines Soaring-Vario am Tragegurt fürs Küstensoaren (Sand, Salzluft, max. ~200 m über Start). Einsatz: **Wilderness/Garden Route, Südafrika, Januar 2027**, mit **5 Geräten** für die Reisegruppe. Nur Mathias hat Android (OnePlus 12), die anderen iPhone → Web-App im Browser **Bluefy**.
- Das Vario funktioniert **voll ohne Handy**. Die App ist Zugabe (Einstellungen, Flugbuch, GPS-Tempo, Wind, Updates).

## Arbeitsweise (bewährt, bitte beibehalten)
- **Firmware-Dateien fortlaufend nummeriert** ausliefern: `sweef_vario_v2_10_N/sweef_vario_v2_10_N.ino` und dazu `sweef_vario_v2_10_N_klein/…_klein.ino` (= gleiche Quelle mit `#define DISPLAY_KLEIN 1` vor dem ersten `#ifndef DISPLAY_KLEIN`). N = letzte Stelle von `FW_VERSION`.
- **App-Versionen fortlaufend:** `sweef_app_v1_0_N.apk`. Direkter Link: `https://github.com/MKVario/sweef/releases/download/<tag>/sweef_app_v1_0_N.apk`.
- **Keine unnötigen App-Updates:** Die App-Nummer zählt nur Commits, die App-Dateien ändern (siehe Build).
- Bei jeder Firmware-Änderung `FW_VERSION` hochzählen. Bei Web-App-Änderungen `VERSION` in `sw.js` hochzählen (Cache, aktuell `sweef-26`).
- Commits/Push auf `main` = Veröffentlichung. Vor dem Push mit `node --check` die Skripte aus `index.html` prüfen.
- Bei Konstruktionen (Gehäuse, Mechanik) immer auch **STEP-Dateien** erzeugen.

## Repo-Aufbau
```
firmware/sweef_vario/sweef_vario.ino   eine Quelle für beide Displays (DISPLAY_KLEIN 0/1)
index.html, sw.js, manifest.webmanifest Web-App (GitHub Pages) – läuft auch in der Android-App
android-app/                            Kotlin + WebView (de.sweef.vario), Brücke SweefNative
.github/workflows/                      firmware.yml, android.yml, release.yml
hardware/                               Platine v5 (Eagle .brd/.sch, Gerber, BOM, CPL), Gehäuse, Schaltpläne
docs/                                   Messdaten (CSV), Diagramme, alter Wissensstand
tools/test_sketches/                    kleine Arduino-Testprogramme
```

## Build & Release (GitHub Actions)
- `release.yml` („Veroeffentlichen“): bei Push auf `main`, **nur** wenn `firmware/**`, `android-app/**`, `index.html` oder Workflows geändert sind. Baut Firmware (groß+klein, `.hex` + DFU-`.zip`) und APK, legt Release `v<FW>-app<N>` an.
- Firmware: `arduino-cli`, FQBN `Seeeduino:nrf52:xiaonRF52840Sense`, Libs: Adafruit DPS310, U8g2, Seeed Arduino LSM6DS3, Adafruit SPIFlash; Flag `-DDISPLAY_KLEIN=0/1`.
- App-Nummer: `APP_NR = git rev-list --count HEAD -- index.html android-app manifest.webmanifest icon-192.png icon-512.png` (android.yml mit `fetch-depth: 0`); `build.gradle.kts` liest `APP_NR`, release.yml liest die Nummer aus dem APK-Namen.
- Signatur: Keystore liegt in `android-app/signatur/sweef.jks`, das Passwort **nur** als GitHub-Secret `SWEEF_KEYSTORE_PW`. Das Passwort nie ins Repo schreiben. Ohne denselben Keystore lassen sich App-Updates nicht über die alte App installieren.
- Update aufs Vario: per Bluetooth aus der App (Befehl `dfu` → Adafruit-Bootloader; MTU 23, PRN 4). Auf Platine v5 bleibt das Display beim Update dunkel (Bootloader setzt D7/D6 auf Low) – normal.

## Hardware
### Controller: Seeed XIAO nRF52840 Sense
- QSPI-Flash: D24 SCK (P0.21), D25 CS (P0.25), D26 IO0 (P0.20), D27 IO1 (P0.24), D28 (P0.22), D29 (P0.23).
- D23 = P0.17 CHG (Ladestatus), D22 = P0.13 HICHG (LOW = 100 mA Ladestrom).
- BAT+/BAT− nur als Pads auf der Unterseite. 5V-Pin = nur VBUS durchgereicht (kein Boost).
- Lader im XIAO: 100 mA, Ladeschluss ~4,18 V. Bei eingeschaltetem Vario meldet er nie „fertig“ (Systemlast ~10 mA hält ihn über der Abschaltschwelle).

### Eigene Platine v5 (34,2 × 46,2 mm, Lasche unten 25 × 8 mm, 2 Lagen, ENIG; 5 Stück bei JLCPCB, Standard-PCBA Rückseite)
| Pin | Funktion |
|---|---|
| D0 / D1 | Taster T1 / T2 |
| D2 | TON (PWM → Filter → PAM8302A) |
| D3 | VERST_EIN (PAM SD, R33 100k Pulldown) |
| D4 / D5 | I²C SDA / SCL (R1/R2 2,2k) |
| D6 | OLED_RES (R21 100k Pulldown) |
| D7 | BOOST_EIN (TPS61040 EN, R24 100k Pulldown) |
| D8 | KOMPASS_INT |
| D9 / D10 | Testpunkte |

- I²C: Display SH1107 0x3C, DPS310 0x77, LIS2MDL 0x1E (WHO_AM_I 0x4F = 0x40), **INA226 0x40** (ID-Reg 0xFE = 0x5449 → daran erkennt die Firmware die Platine: `platine = platineErkennen()`).
- Strommessung: INA226 mit Shunt **R10 0,1 Ω** in der Akku-Plusleitung. Shunt-LSB 2,5 µV → **0,025 mA**. Entladen = positiv, Laden = negativ.
- Display-Versorgung: TPS61040 → **13 V (VPP)**, Teiler R22 1 MΩ / R23 105 kΩ (12,97 V). **Nachgerüstet: 10 pF C0G parallel zu R22** (fehlte im Entwurf → Display pulsierte, ~15 V). In der nächsten Platinenversion einen eigenen Lötplatz dafür vorsehen.
- Displayglas **GoldenMorning GME128128-02** (1,5", SH1107, 128×128, 24-pol. FPC 0,5 mm, Kontakte auf der Vorderseite). Stecker **XUNPU FPC-05FB-24PH20** (LCSC C2856831). VPP laut Datenblatt 12,5–13,5 V.
- Vorderseite Lasche (selbst gelötet): C20, C21 4,7 µF 0603; C22 4,7 µF 25 V 0805; R20 910 kΩ (IREF); R21 100 kΩ.
- Testpunkte (Rückseite, Lasche unten, links→rechts): TP1 D9, TP2 D10, TP3 5V, TP4 INA-Alert, TP5 3,3 V, TP6 13 V, TP7 GND.
- Rückseite, Lasche unten: links J1 Akku (oben +, unten −), rechts J3 Taster (oben T1, Mitte T2, unten GND), oben rechts J5 Lautsprecher. XIAO-USB-C zeigt nach rechts über den Rand. BAT+/BAT− des XIAO werden von vorne durch zwei Durchkontaktierungen gelötet.
- Bekannte Fehler/Lehren v5: 0402-Footprint-Padabstand zu groß (JLC Option D) → Generator korrigieren (Padmitten ~±0,5 mm); Cff an R22 fehlte; Bauteilnamen fehlen im Bestückungsdruck; Lasche evtl. unnötig (v6 ohne Lasche denkbar).
- Die Eagle-Generator-Skripte (Python) sind **nicht** erhalten; die `.brd` in `hardware/platine_v5/` ist die Quelle.

### Prototyp/Testbrett (läuft parallel)
- Breakouts: DPS310, SH1107-Modul 128×128 (eigene Versorgung), PAM8302 an Lautsprecher LSF-13 (8 Ω). Variante `klein` = altes 128×64-Display.
- Mobiles Altgerät: 300-mAh-Akku. Problem Ruhestrom war die falsche Akkugröße (Einstellung `ka`) + PAM an 3,3 V.

### Akku
- Platine v5: **500 mAh LiPo 503035** (Sunkoo). Gemessen: **550 mAh** nutzbar bis 3,40 V.
- Tabelle `V500` (0–100 % in 5-%-Schritten): 3,400 3,480 3,518 3,573 3,636 3,705 3,752 3,779 3,797 3,817 3,832 3,853 3,892 3,935 3,967 3,980 3,988 3,996 4,010 4,046 4,123. Abweichung zur echten Restladung max. 6 Prozentpunkte. Neue Messung (7./8.11.) ergab fast dieselbe Kurve: 3,418 3,478 3,518 3,569 3,621 3,682 3,734 3,769 3,791 3,809 3,822 3,833 3,865 3,922 3,965 3,986 3,993 4,000 4,014 4,065 4,144.
- Einstellung `ka` (Akkugröße mAh): < 400 → Tabelle V300, sonst V500.

## Messwerte Platine v5 (Firmware 2.10.40/41)
| Zustand | Strom |
|---|---|
| Aus (Tiefschlaf) | **25 µA** (INA226 im Power-Down; vorher 0,6 mA) |
| Ein, Display aus | ~5 mA |
| Ein, Display niedrigste Helligkeit | ~25 mA |
| Ein, Display volle Helligkeit | ~43 mA |
| Piepen Stufe 6 (während Ton) | ~400 mA (klingt ohne Gehäuse kratzig) |
| Laden | netto ~90 mA in den Akku (CC), danach CV bei 4,17–4,18 V |
- Laufzeit 500er bei niedrigster Helligkeit: **20,5 h** (Mittel 26,7 mA). Laden 50 → 100 %: ~3 h.
- Display braucht selbst bei Kontrast 1 ~20 mA aus dem Akku → Grundlast der Ansteuerung (Takt/Vorladung/VCOMH).

## Firmware – wichtige Stellen
- `FW_VERSION`, `DISPLAY_KLEIN`, Pin-Defines oben in der Datei.
- `platineErkennen()`, `anzeigeStrom(bool)` (Boost D7 + PowerSave), `displayTakt()` mit `TAKT_VARIANTEN[8][3]` (D5/D9/DB; Variante 0 = Datenblatt 0x80/0x1D/0x35), Einstellung `dk`.
- Display-Init Platine: D7 HIGH → Reset-Puls D6 → `initDisplay` → `0xAD 0x80` (interne Ladepumpe aus) → `displayTakt()` → clear → PowerSave 0. Aus: Display aus, dann VPP aus.
- **2.10.47 (29.12.): Display ging beim Verstellen per App aus** (Meldung Mathias). Vermutete Ursache: `displayAusrichten()` schickte bei JEDER Einstellung D5/D9/DB bei laufendem Bild. Jetzt: nur bei `dr`/`hl`/`dk`/`reset`, Takt nur wenn die Variante wechselt (Bild kurz aus/ein), „Display ein“ (0xAF) alle 5 s wiederholt, Verstellen per App zählt als Tastendruck (`letzteTaste`, wegen `ds`), Lesepuffer `/einst` 240 → 320. Bestätigung am Gerät durch Mathias steht aus.
- `kontrast()`: Helligkeit % quadratisch auf 1…255.
- Großes Display: Hauptbild seit 2.10.42 um `OBEN = 4` Pixel nach oben (passend zum Gehäusefenster).
- INA226: `inaSchreiben/inaLesen/inaSchlafen` (0x4120 = Power-Down), `stromMessen()` 1×/s Einzelmessung (Config 0x4527, 16× Mittelung), `verbrauchMah` ab Abziehen des USB-Kabels.
- `tiefschlaf()`: Flash DPD, Verstärker aus, Display aus, INA aus, D6 LOW, DPS idle, IMU aus, `systemOff(PIN_TASTE1, LOW)`.
- Flash-Start: `qspiAus()` + `speicherPerHand()` (Bit-Bang-Reset 0xFF,0x66,0x99,0xAB) vor `flash.begin` – behebt „Daten fehlt“ nach USB-Reset. Selbsttest zeigt dann „OK*“ wenn gerettet.
- `selbsttest()` (beide Tasten 5 s): Druck, Lage, Daten, auf Platine zusätzlich Kompass und Strom, Akku.
- Lautstärke Testbrett: `LAUT_TABELLE {0,15,30,60,125,250,500}` = Rechteck-Tastgrad in ‰ (`HwPWM3`).
- 1.12.: Mit 2.10.44 (Rechteck) **und neuem Lautsprecher klingt es sauber** → Kratzen kam vom alten Lautsprecher bzw. dem Sinuston aus 2.10.43. Die Begrenzung aus 2.10.45 (max. 7,5 %) wurde in **2.10.46 wieder entfernt** (= Stand 2.10.44).
- Ton: 2.10.43 hatte einen Sinuston per `NRF_PWM3` + EasyDMA (125 kHz Träger) – klang „komisch knisternd“, daher in **2.10.44 zurück zum Rechteck** (Code im Commit 443ba8f). Vermutung Kratzen: Übersteuerung des PAM8302A (Verstärkung 2·80k/(10k+R31 10k) = 8, Filter R30 1k/C40 33n ≈ 4,8 kHz) oder defekter Lautsprecher – Mathias prüft den Lautsprecher. Abhilfe Hardware: R31 auf 68–100 k.
- Einstellungen: Tabelle `EINST[]` (Kürzel, Typ, Zeiger, min, max), Text max. ~300 Zeichen (`chrEinst.setMaxLen(300)`, knapp!).
- BLE-Dienst `7e5e0001-…`: Einstellungen `…0002`, Befehle `…0003`, Live `…0004` (max. 150 Zeichen), Daten/Flüge `…0005`, Info `…0006`. Nur eine Verbindung.
- Live-String u. a. `ak` (%), `av` (mV), `ld` (lädt), `us` (USB), auf Platine `ma` (0,1 mA), `mh` (0,1 mAh). Info-String u. a. `tr=grund,sek,anzahl`, `aw=n`.
- Befehle: `null`, `reset`, `test=…`, `ls=…`, `suchen`, `fl_liste`, `fl_hol=…`, `fl_loeschen`, `zeit=…`, `gs=…`, `wi=…` (Wind), `su=…` (Sonnenuntergang), `dfu`, `spfrage=…`, `pin=…`, `nm=…`, `gt=…`, `last=N` (Belastungstest).
- Bedienung: T1 kurz lauter, T2 kurz leiser, T1 2 s → Aus (mit T2 bestätigen), T2 3 s Höhe 0, beide 5 s Neustart + Selbsttest, T1 Doppelklick Flugmessung stoppen, Doppeltippen (IMU) entstummen.

## App (index.html + Android)
- Web-App läuft auch im Android-WebView. Android-Dienst hält BLE im Vordergrund, schickt GPS-Tempo (`gs`), Wind (`wi`, Kreisfit aus GPS, `Wind.kt`) und Sonnenuntergang (`su`).
- Einstellungen: Array `FELDER` in index.html (`[kürzel, gruppe, titel, einheit, min, max, schritt, typ, hilfe]`).
- Akku-Protokoll: 1 Punkt/Minute, CSV `Datum;Uhrzeit;Minuten;Akku_%;Spannung_V;Laedt;USB;Strom_mA;Verbraucht_mAh`. Schalter „Strom anzeigen“ (nur App, `localStorage sweefStrom`).
- Windows: Wenn Windows das Sweef gekoppelt hat, bekommt Web Bluetooth keine Live-Daten → Gerät in Windows entfernen. Laptop-Deckel: „Nichts unternehmen“.

## Gehäuse (Fusion 360, Stand 29.11.2026)
- Fusion: Admin Project → Dokument **„Vario“** (ungespeichert erst nach Ansage speichern!). Dateien: `D:\3D\Vario\Gehaeuse gedreht\` (nur **STEP**, kein STL/f3d doppelt).
- **Aktuelle Druckdateien** (Stand 20.12.) als Kopie in `D:\3D\Vario\Druckdateien\` – nach jeder Änderung dort mit aktualisieren. **Endgültige Teile (28.12.)** zusätzlich in `D:\3D\Vario\Druckdateien endgueltig\`: Front Zebra, Deckel, Magnetplatte, Gurtplatte (alle +7) – bei Änderungen dort auch ersetzen.
- **Zebra-Variante (Stand 22.12.):** Komponente „Front +7mm Zebra“ (x −210) = Kopie von „Front gedreht +7mm“ (Stand 20.12. abends) mit Farbschicht vorne z −2…−1. **Kein Türkis mehr.** Außen **0,8 mm weiß** (Seitenansicht komplett weiß), dann **2 mm blau**, dann Zebra-Zone (= Außenkontur 2,8 mm nach innen: x ±16,35, Bögen R7,2 unten / R6,7 oben), Ränder 1 mm um Displayfenster (x −14,6…14,65, y −9,2…19,9); Taster-Ring bis **r 8,1** um (±9,15/−28,75) (Taster Metzler K12-TE: Kopf-Flansch Ø13,8 → r 6,9 verdeckt, 1,2 mm Ring sichtbar), Symbole **schwarz** mit Kreis r 3,5: „+“ bei x −9,15 (von vorne rechts), „−“ bei x +9,15, Mitte **y −16,6** (1,75 mm über dem Tasterkopf), 4,4 mm, Balken 1,3. 18 Spline-Streifen (Abstand 6,4, Breite 2,8/3,6, verjüngt), nur in der Zone, eigene Körper „Zebra Streifen NN“. **Ränder (außen 2 mm, Display, Taster, Symbolkreise) seit 22.12. blau** = eigene Körper „Rand blau 1…6“, Darstellung „Sweef Blau“ (Kopie von Tuerkis, RGB 20/80/200). Farben „Sweef Weiss/Schwarz/Blau“. Weiße Inseln über der PETG-Tasche (0,3 mm dünn, nicht mit dem Gehäuse verbunden) = eigene Körper „Weiss Stueck N“ (auch weiß drucken). Datei `sweef_front_gedreht_plus7mm_zebra.step` (auch in Druckdateien). Kopie → Änderungen am Gehäuse +7 werden **nicht** übernommen (Neuaufbau per Skript: Komponente löschen, Gehäuse kopieren, Design neu erzeugen).
- **24.12.: Seitenstreifen verworfen** – im Druck haften die schwarzen/weißen Streifen in der Wand nicht nebeneinander (Gehäuse und Deckel). Komponenten „Front +7mm Zebra Seite“ und „Deckel +7mm Zebra Seite“ liegen im „Archiv alte Entwuerfe“, STEP-Dateien in `D:\3D\Vario\Gehaeuse gedreht\Archiv\`. Aktuell: „Front +7mm Zebra“ (nur Front, Seiten weiß) + normaler „Deckel +7mm“. Keine schmalen Farbstreifen über die Wandhöhe mehr vorschlagen. Aktuelle Gehäuse sind damit nur noch 2.
- *(Historie)* **Zebra Seite (22.12., Test Druckzeit):** Komponente „Front +7mm Zebra Seite“ (x −260) = Kopie von „Front +7mm Zebra“ + schwarze Schrägstreifen rundum an der Außenwand: Haut 0,8 mm tief (Außenkontur − 0,8), z −2…13, 22 Bänder (Abstand 6,4, Breite 3,6/2,8, verjüngt, Steigung 1,2 in y pro mm z), eigene Körper „Seitenstreifen 01…26“, keine Überlappungen. Streifen schneiden auch kleine Kerben in den weißen 0,8-mm-Frontrand. Datei `sweef_front_gedreht_plus7mm_zebra_seite.step` (3,3 MB, auch in Druckdateien). Passender Deckel: Komponente „Deckel +7mm Zebra Seite“ (x −260) = Kopie von „Deckel +7mm“, gleiche Bänder (gleiche Formel, laufen über die Fuge und die Fase weiter), Haut 0,8 mm, Öse (x ±7,5, ab y 31) bleibt weiß, Körper „Deckel weiss“ + „Seitenstreifen 01…23“. Datei `sweef_deckel_plus7mm_zebra_seite.step` (auch in Druckdateien). Fuzzy Skin malt Mathias selbst (USB-Fenster frei).
- **Seit 20.12. nur noch +7** („Front gedreht +7mm“, „Deckel +7mm“, „Halter Magnetplatte +7“, „Halter Gurtplatte +7“). Alle anderen Claude-Entwürfe (v5 Entwurf, gedreht Entwurf, v2, +5, Deckel v2/+5) liegen ausgeblendet in der Komponente **„Archiv alte Entwuerfe“**. Angaben zu +5/v2 unten sind nur noch Historie.
- Mathias' Original-Gehäuse (Körper136 + „Gehaeuse einfarbig“ bei x +50) nicht anfassen. Komponenten von Claude: „Gehaeuse gedreht v2“ (x −60), **„Front gedreht +5mm“ (x −110, aktuelle Hauptvariante)**, „Front gedreht +7mm“ (x −160, seit 30.11. **gleicher Stand wie +5** – große Kammer, neue Dichtung, Deckel mit Laschen/Öse/Stütze; Exporte `sweef_front_gedreht_plus7mm(_ein_teil).step`, `sweef_deckel_plus7mm(_ohne_stuetze).step`), „Deckel v2/+5mm/+7mm“ (gleiche x-Lage), „Schablone PETG-Scheibe“ (x −210). „Gehaeuse gedreht (Entwurf)“ = verworfen, ausgeblendet.
- Koordinaten (mm, Komponente): y nach oben (Gerät), x quer, z = Tiefe; Front außen z −2, Front innen z 0, Rand z 13. Blick von vorne spiegelt x: **„von vorne rechts“ = −x**. Außen x ±19,15, y −41,65…33,25 (74,9 mm), Rundung unten R10 (Mitte ±9,15/−31,65), oben +5: R11,5 / +7: R9,5 / v2: R14. Wand 1,5 (v2: 2,0), Front 2,0.
- Aufbau (gedreht): Platine + Display um 180° gedreht (Firmware: „Display drehen“ an), Lasche oben, Platine y −18…28,2. Glas (33,9 × 37,3 × 1,45, hängt nur am FPC, nicht verklebt) +5: y −12,55…24,75; Glastasche x ±17,15, z −1…0, ohne Eckrundungen; FPC-Schlitz oben x ±6,5. Fenster +5: x ±13,53, y −10,25…16,81 (oben 1 mm kleiner gemacht). PETG-Scheibe 0,7 mm: Tasche z −1,7…−1,0, 34,3 × 31,66 (Fenster ±2,3 mm in y); Schablone 34,1 × 31,46.
- Taster M12x1 bei (±9,15 / −27,75) – in +5 und +7 mm seit 30.11. bei **y −28,75**, modelliertes Gewinde ISO M12x1 6H + Versatz 0,2 mm im Ø (Teststück „2“ passt perfekt). Gewinde mit **0,12 mm** Schicht drucken (Höhenbereich-Modifikator 0…2,2 mm, Rest 0,2) – noch von Mathias zu bestätigen.
- USB-C-Fenster in −x-Wand: **+7 (alle 3 Gehäuse) seit 23.12.: y 5,61…15,35** (3 mm nach oben, weg vom Lautsprecher; vorher 2,61…12,35), z 4,35…8,05, volle Rundungen (Buchse 3,3 mm hoch). Grund: Buchsenmitte liegt laut Platinendaten bei y_brd 17,72 → bei Platine y −18…28,2 also y 10,48; altes Fenster zwang die Platine 2 mm in die Trennwand (y −19).
- **23.12. (+7, alle 3 Gehäuse):** Seitenwände innen neben der Platine auf x ±17,5 zurückgenommen (y −19…22, z 0…10; vorher ±17,15, nur 0,05 Luft zur 34,2 breiten Platine). Obere Dome unten für den FPC-Stecker J2 ausgespart (|x| 6,3…8,8, y 26,3…27,5, z 5,4…6,6). Display/Glastasche unverändert (Wunsch Mathias); im Modell ragt die Innenrundung R7,5 oben ~0,5 mm über die Glasecken – falls es mit PETG-Scheibe klemmt, dort freischneiden. Zebra Seite: Seitenstreifen jetzt 01…27, keine Überlappungen.
- **23.12. (+7, alle 3 Gehäuse): PETG-Tasche und Glastasche 0,3 mm nach hinten:** Front vor der PETG-Scheibe jetzt **0,6 mm** (vorher 0,3) → PETG-Tasche z −1,4…−0,7 (weiter 0,7 tief), Glasauflage z −0,7 (Glastasche nur noch 0,7 tief). FPC-Schlitz unten unverändert z −1. Zebra (beide): die zusätzlichen 0,3 mm (z −1,7…−1,4) sind ein eigener durchgehender Körper **„PETG-Auflage einfarbig“** (Rahmen x ±17,15, y −10,55…21,11 ohne Fenster, Darstellung weiß), Farbkörper dort nur z −2…−1,7. USB-Fenster-Höhe (z) NICHT mitverschoben – Höhe am einfarbigen Probedruck prüfen (Glas/Platine sitzen 0,3 höher).
- Lautsprecher 15 × 10 × 3 (Rundungen R5, Kabel 0,8 mm, Kabel kommt an der Magnetseite raus): steht hochkant, Membran zur Bodenwand. Kammer innen x ±7,9, Tiefe 4,2 (y −40,15…−35,95), Wände 1 mm bis z 10,5, untere/obere Ecken im Gitter nach R5,2. Kabelschlitz −x-Seite an der Rückwand (y −37,95…−35,95), ab z 3 offen. Gitter: 7 senkrechte Schlitze 1,2 breit, z 0,6…9,8, Rand folgt der Lautsprecher-Rundung.
- **+5 mm seit 30.11.: große Kammer** (Lautsprecher + Taster): Trennwand y −20…−19 quer (x ±17,7, z 0…12,2) mit TPU-Streifen oben (Teil von „Dichtung TPU“), Kabelschlitz 2 mm bei x −13…−11 ab z 6. Alte geschlossene Lautsprecherkammer entfernt; stattdessen Kragen um den Lautsprecher (Stadion R5,2/R6,2, 3,6 tief) + 2 Rippen dahinter (x ±5, y −37,05…−36,05). Deckel +5: Feder über der Trennwand, TPU-„Zunge“ in den Schlitz (z 9…12,6), Kragen an Trennwand und über dem Lautsprecherkragen ausgespart. Grund: Rückvolumen ~5 cm³ statt 0,2 cm³, Drucksensor bleibt getrennt.
- Dome M2-Einschmelzgewinde (Ø5,5, Loch Ø3,2 × 5 tief, ab Absatz 4,2): unten (±14,67 / −36,28) ab z 0; oben (±9,3 / 30,25), Lücke 13,1 mm fürs FPC, hängen ab z 4,5 (über Lasche + FPC-Stecker) mit 45°-Kegel.
- Dichtung: Absatz im Rand z 12,2…13 (außen 0,5 mm Lippe bleibt), TPU-Dichtung bündig (Körper „Dichtung TPU“, Multi-Material). Deckel 2 mm (z 13…15), M2-Senkkopf (Ø2,4 + 90°-Senkung Ø4,2), Kragen innen 1 × 2,3 mm (0,2 Luft, an Domen ausgespart), Feder 0,6 × 0,4 mittig über der Dichtung. Über der Kammer PETG-Stempel + TPU-Polster (z 10,2…11,2, 0,3 Pressung) mit Zunge in den Kabelschlitz bis z 3,6.
- **+5 mm seit 30.11.: Dichtung neu** – Außenwand bekommt einen Ansatz 0,5 mm breit bis z 15 (3 mm über dem Absatz), Absatz (innen 1,0 mm, Domköpfe, Trennwand) bei z 12,0, darauf **1 mm TPU** (z 12…13, Löcher Ø2,4, Kabelschlitz). Deckel liegt innerhalb des Ansatzes (außen 0,65 mm schmaler, 0,15 Luft), Oberkante bündig mit dem Ansatz (z 15), Feder 0,4 drückt ins TPU.
- **Deckel +5 mm (30.11.)**: Ringfedern um die 4 Schraubenlöcher (r 1,6…2,2, 0,4 hoch). Membran-Mulde Ø20,6 × 0,3 innen + 7 Löcher Ø2,2, Mitte (0 / 12). Außen 2 Laschen fürs 20-mm-Klettband (x ±8,5…13,5, y −20…4, Durchgang 21 × 2, Balken 1,5 → Oberkante z 18,5) + Öse Fangleine (x ±4, y 26,5…30,5, Loch Ø2,5 quer). Druck: außen nach unten, Laschen auf dem Bett; eigene Stütze als Körper „Stuetze PETG“ (z 15,4…18,5, 0,4 Abstand zu den Laschen) + „Stuetze Interface PLA“ (0,4 direkt am Deckel + Laschen-Durchgang). Dateien: `sweef_deckel_plus5mm.step` (mit Stütze), `sweef_deckel_plus5mm_ohne_stuetze.step`. **7.12.: Laschen-Fuß gerundet** (Deckel +5 und +7): außen + Seiten R1, innen im Kanal R0,5. Stütze angepasst: PETG-Freiraum um die Laschen bis z 16,4 auf 7,1…14,9 / −21,4…5,4 erweitert, darin PLA-Ring z 15…16,4, der sich an die Rundung schmiegt. Geprüft: PETG berührt den Deckel nirgends (min. 0,4 mm), nur PLA liegt am Deckel; PETG-Platte hebt sich senkrecht ab, PLA-Stege unter den Laschenbalken seitlich (x) herausschieben. Im Kanal seit 7.12.: oben + unten 0,4 PLA, dazwischen PETG-Kern (Körper „Stuetze PETG Kanal 1/2“, z 15,4…16,6, y −18,1…2,1, ≥0,36 mm Abstand zum Deckel).
- **+7 mm seit 30.11. abends – Dichtung über den Kragen (Wunsch Mathias):** Wand wieder **2,0 mm** (außer Lautsprecherbereich x ±9,7 unten, dort 1,5). Außen 1 mm voll bis z 13 (Deckel liegt darauf, Deckel = Originalgröße ±19,15, z 13…15). Innen **Absatz 1 mm breit, 3 mm tief (z 10)**, darauf **1 mm TPU** (z 10…11). Deckelkragen 1 mm breit, 0,2 mm Luft zur Stufe → 0,8 mm drücken **0,4 mm ins TPU** (Kragen z 10,6…13). Dome und Trennwand enden auf z 10, TPU läuft als Kappe darüber (Ø5,5, Loch Ø2,4), Deckel hat dort Stempel Ø5,5 bis z 10,6 bzw. Rippe auf der Trennwand; Schraube geht durch Stempel + TPU (M2-Schrauben **3 mm länger** als vorher). Domlöcher Ø3,2 jetzt z 5,5…10. Obere Dome (+7) unten mit **45°-Keil spitz zur Wand** (Ebene z = 33 − y, von y 27,5/z 5,5 bis Wand y 31,25/z 1,75), Lücke Dom–Wand geschlossen. Alte Randfeder/Ringfedern entfernt. USB-Fenster neu geschnitten. +5 hat noch die Ansatz-Variante.
- **17.12.: TPU bei +7 komplett entfernt** (lässt sich nicht gut drucken), keine Dichtung. Deckelkragen, Domstempel und Trennwandrippe reichen jetzt bis z 10,0 und liegen direkt auf Absatz/Domen/Trennwand; Deckel liegt außen auf z 13. Nur noch Gehäuse aus PETG, `_ein_teil` entfällt.
- **20.12.: Schraubpositionen (+7) nach innen versetzt** (Loch im Deckel lag nur ~0,15 mm neben der Kragen-Außenkante): unten **(±13,67 / −36,28)** (1 mm Richtung Mitte in x; mehr geht nicht wegen Taster M12 – Domkante jetzt 6,03 mm von der Tasterachse), oben **(±9,3 / 29,25)** (1 mm nach unten; Keil-Ebene z = 33 − y unverändert, über der Platine weiter ≥ z 4,8). Dome, Einschmelzlöcher, Deckellöcher, Stempel, Senkungen mitverschoben (Skizzenpunkte verschoben). Wand Loch→Kragenrand jetzt unten 1,1 mm, oben 1,6 mm. +5 unverändert.
- **20.12.: Lautsprecherring (+7) zum Gehäuse geschlossen:** Block x ±9,7, y −40,15…−38,15, z 0…13 (+ oben y −40,65…−40,15, z 10…13) massiv, nur die Lautsprecheröffnung (Stadion R5,2, Mitten ±2,5 / z 5,2) frei. Block oben bei **z 12** (1 mm tiefer als Rand), Deckel dort ausgespart (x ±9,9, y −40,65…−37,95, z 8…12) → Deckelplatte-Stück z 12…13 liegt auf dem Block (Ecken an der Wandrundung freigeschnitten). **Deckelkragen (1 × 3 mm, z 10…13) läuft jetzt auch über dem Lautsprecher durch** (gerade y −40,45…−39,45, an den Ecken r 7,8…8,8 um (±9,15/−31,65)); Block hat dafür eine Nut (r 7,6…9,0 bzw. y −40,65…−39,25, z 10…13). **Stand 20.12. abends (Mathias):** Nut im geraden Teil (|x| ≤ 9,15) von Mathias wieder voll bis z 12 gefüllt (Extrusion80) – Block dort oben flach auf z 12, Deckelplatte-Stück (z 12…13) liegt darauf; Deckelkragen dort entfernt (|x| ≤ 9,35). Nutrest am Blockende (|x| 9,15…9,7) ebenfalls bis z 12 gefüllt, Deckelkragen bis |x| 9,9 entfernt → Block oben über die ganze Breite flach; Nut + Kragen nur noch ab |x| > 9,9 (über dem Absatz). Wandinnenseite z 12…13 zwischen |x| 9,15 und 9,75 auf den Bogen r 9 gebracht (vorher 0,02-mm-Versatz am Blockende), Deckel dort passend frei. **Magnettaschen genau 2,0 tief** (Deckel z 13…15, Boden 0,8; Magnetplatte z 15…17) → Magnete liegen bündig, keine Lücke.
- **22.12.: Deckel +7 innen flach für Akku (Klebeband):** Fläche x ±16,9, y −19,0…23,5 auf **z 12,2** aufgefüllt (= Höhe der Magnetsockel). Membranmulde Ø20,6 um (0/−4,2) frei (jetzt 1,1 tief), 3 Luftrillen 1,5 breit × 0,5 tief (z 12,2…12,7): nach ±x bis zum Kragen (y −4,2) und nach +y bis y 23,8 → Akku darf die Membran überdecken, Luft kommt über die Rillen. Neuer Akku geplant: **503040, 600 mAh** (5 × 30 × 40 mm, PH2.0-Stecker), App `ka` = 600. Platinenhöhe (Glas vorne → höchster Punkt XIAO) von Mathias noch zu messen → Luft Akku/XIAO prüfen.
- **19.12.: Trennwand Lautsprecherkammer (+7) mit Nut und Feder:** Wand 2,8 mm (y −21,8…−19,0, nur zur Lautsprecherseite verbreitert, Platinenkante bei y −18 bleibt frei), Nut 1,2 × 1,5 (y −21,0…−19,8, z 8,5…10), Kabelschlitz x −13…−11 ab z 6 durch die ganze Wand. Deckel: Rippe 2,8 breit z 10…13 liegt auf der Wand, Feder 0,8 breit (y −20,8…−20,0, z 8,7…10) fährt in die Nut (0,2 Luft rundum).
- **17.12.: Magnethalter (+7)** statt Laschen/Öse/Stütze am Deckel. **Membranloch + Magnetring mittig auf dem Deckel: Mitte (0 / −4,2)** (alte Membran bei (0/12) zugemacht). Membran-Mulde Ø20,6 × 0,3 innen + 7 Löcher Ø2,2. 6 Magnete **6 × 2 mm** auf Kreis r 14,5, Winkel 30°/90°/…; **von außen eingeklebt**: Taschen Ø6,2 von außen (z 12,9…15), innen Sockel Ø8 (z 12,2…13) als Boden 0,7. Komponente **„Halter Magnetplatte +7“**: 34 × 37 R5 mittig, z 15…18,5, Magnettaschen Ø6,2 **von oben** (zum Deckel, z 15…17,1, Boden 1,4), Luftmulde Ø21 × 0,8 + Querrinne 3 × 0,8, 4 × M2-Senkkopf (Ø2,4, Senkung Ø4,2 zur Deckelseite) bei (±12 / −4,2±14,5). Komponente **„Halter Gurtplatte +7“**: gleicher Umriss, z 18,5…23,5, U-Kanal fürs 20-mm-Klettband 21 breit × 2,5 hoch quer (in x), Wände mit M2-Einschmelzlöchern Ø3,2 × 4,5. **18.12.: Gurtplatte mit Bügel** – Vario sitzt immer auf der **linken Seite des Piloten**. Bandführung: festes Ende im Kanal geklemmt (7 Klemmrippen 0,8 × 0,5, x −12…12), zeigt nach rechts (von vorne, −x), einmal um den Tragegurt, kommt von hinten/rechts zurück, durch den Bügel links (+x) und wird nach rechts zurückgezogen und festgeklettet → Zug auf den Bügel nach **hinten und rechts**. Bügel daher **45° nach hinten (+z) abgewinkelt** (Drehachse parallel y durch x 17 / z 23,5), Rahmen 4 mm dick, Seitenteile 4 mm, Schlitz 3 × 21,5 (Ecken R1,2), **Schlitzkante rundum R0,8** (Fillet mit Tangentenkette am flachen Bügelkörper vor dem Drehen, sonst Stufen an den Schlitzenden), Außenkante + Seitenteile R1; reicht bis x 24,8 / z 28,5. Druck: Kanalseite (z 18,5) aufs Bett, Kanal = 21-mm-Brücke. Fusion-Falle: moveFeatures-Transform ist in **Weltkoordinaten** (Drehpunkt mit occ.transform2 umrechnen). **19.12.:** Klettband ist **1 mm** dick → Kanal nur noch **1,2 mm** hoch (z 18,5…19,7, Boden aufgefüllt), Klemmrippen 0,5 (z 19,2…19,7) → 0,7 mm Durchgang. **Deckel: Öse für Sicherheitsschnur an der Oberkante** als flache Lasche in Deckelebene: x ±5, bis y 41,5 (Rundung R5 um (0/36,5)), z 13…15 (außerhalb des Gehäuses bis z 12), Loch Ø3,5, Lochkanten oben/unten R0,6, Innenecken Lasche/Deckel R2 (in der Ebene). Außenkante der Deckel-Rückseite (z 15) rundum inkl. Öse mit **Fase 0,6**. Alte 0,1-mm-Scheibe vom zugemachten Membranloch (0/12) innen entfernt. **20.12.:** Öse unten (Teil z 12…13 außerhalb des Gehäuses) rundum Fase 0,6. Gurtplatte: Füllung „Kanal flacher“ stand 0,5 mm über die −x-Stirnseite (bis x −17,5) → bei x −17 abgeschnitten. **22.12.: Klemmrippen um 0,6 mm verlängert** (Klettband klemmte nicht): jetzt 1,1 hoch (z 18,6…19,7), nur noch 0,1 mm Spalt zur Magnetplatte (Feature „Klemmrippen +0,6“). **29.12.:** Rippenfuß (Übergang zum Kanalboden, z 19,7) beidseitig Hohlkehle R0,5 (Feature „Klemmrippen Fuss rund“); Spitzen bleiben scharfkantig, Höhe unverändert. Dateien `sweef_deckel_plus7mm.step`, `sweef_halter_magnetplatte_plus7mm.step`, `sweef_halter_gurtplatte_plus7mm.step`.
- Exporte: normal (Gehäuse+TPU bzw. Deckel+TPU als getrennte Körper) und `*_ein_teil.step` (alles PETG, zum Testen).
- **Fusion-Fallen:** `print()` kommt seit 7.12. manchmal nicht an → Ausgabe per `raise Exception('AUSGABE …')` (Achtung: macht Änderungen im selben Skript rückgängig, nur in reinen Lese-Skripten). Nach `rollTo` + `setDistanceExtent` sind die `participantBodies` zurückgesetzt → neu setzen! Prüfen, ob „Vario“ das aktive Dokument ist. Vor STEP-Export **nichts isolieren/ausblenden** – ausgeblendete Komponenten werden leer exportiert (~4 KB)! Dateigröße prüfen. Skript bricht ab → ganze Transaktion zurück. Profilwahl bei Ringen nicht über Schwerpunkt (liegt in der Mitte). Profil-Zugriff auf Features von Mathias kann Fehler werfen → try/except. Neue Features immer ans Ende (`timeline.moveToEnd()`); später hinzugefügte Ränder überdecken frühere Ausschnitte → Ausschnitt neu schneiden.
- Bei Unklarheit zur Richtung („höher“, „unten“) erst nachfragen oder Foto abwarten.

## Offene Aufgaben (Reihenfolge)
1. **Display-Takt-Test auswerten:** Mathias misst Stufen 0–7 (`dk`) – Strom + Bild ok? Beste Stufe fest einbauen, Regler wieder entfernen.
2. **Akkuanzeige 100 % / „voll“** per INA226: Akkustrom einige Minuten < ~3 mA beim Laden → 100 % (zeigt bisher 99 %).
3. Lautsprecher im Gehäuse testen; falls Stufe 6 weiter kratzt → höchste Stufe auf der Platine in der Firmware begrenzen.
4. Tests nach Zusammenbau: 5 Geräte nebeneinander 24 h, Fahrtwind-Test (Membranloch), Dichtigkeit, Hitze/Sonne, BLE-Reichweite, Fall, erster Flug im Vergleich zum Prototyp.
5. Inbetriebnahme der restlichen Platinen (Checkliste: https://claude.ai/artifact/FqaXRYFFArvTSSRZs2M4Eq).
6. Später: Kurzanleitung für die Freunde, Platine v6 (Cff-Platz, 0402-Footprint, Bestückungsdruck, evtl. ohne Lasche), Profil-Export, Firmware-Watchdog.
- Geparkt: Sweef XL (GPS, FANET, Luftraum) als eigenes Projekt.
