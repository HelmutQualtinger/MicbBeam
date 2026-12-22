[🇬🇧 English](README.md) · **🇩🇪 Deutsch** · [🇮🇹 Italiano](README.it.md)

# MicbBeam – 4-Mikrofon-Array: Laufzeitdifferenzen, Ortung und Fokussierung

**Live-Demo:** https://helmutqualtinger.github.io/MicbBeam/

<img src="preview.jpg" align="right" width="50%" alt="Illustration: Mikrofon-Array fokussiert Schallwellen">

Interaktive Browser-Simulation eines ebenen Mikrofon-Arrays mit vier Mikrofonen. Sie zeigt,

- wie aus den Laufzeitdifferenzen (TDOA) zwischen Mikrofonpaaren Hyperbeln entstehen und wo sich diese schneiden (Ortung der Quelle),
- wie groß die mögliche Quellfläche bei Messfehlern der Laufzeiten ist,
- wie stark ein auf einen Punkt fokussiertes Array (Delay-and-Sum) Signale aus anderen Richtungen dämpft,
- wie die vier Kanalsignale und ihre Summe auf einem Mehrkanal-Oszilloskop aussehen.

Alles steckt in einer einzigen Datei ohne Abhängigkeiten: `index.html` (HTML, CSS, JavaScript, Canvas).

## Start

Online über die Live-Demo oder lokal:

```bash
open index.html
```

Die Datei läuft direkt im Browser (getestet mit Brave und Chrome), ein Webserver ist nicht nötig.

<br clear="right">

## Tonausgabe (synthetische Töne und Radio)

**▶ play** gibt das unter *signal shape* gewählte Signal über den Lautsprecher aus: die synthetischen Töne (Dauersinus, Dauerdreieck, Glockenburst, Dreiecksburst; beide Bursts sind 0,5 s breit und wiederholen sich alle 1,5 s; das Oszilloskop zeigt den kompletten Burst (Hüllkurvenband, wenn der Träger nicht aufgelöst wird)) oder einen **Radiosender** aus demselben Menü (Ö1, Ö2 Wien, Ö3, SRF 1/2/3, Rai Radio 1/2/3). Ein Stereo-Stream wird zu Mono summiert (L + R). Jedes Mikrofon erhält eine Kopie, verzögert um die Laufzeit vom Testpunkt (Mausposition) plus die Steering-Delays, falls aktiv, gewichtet mit 1/r; die vier Kopien werden summiert. Das ist dieselbe SUM/4-Kurve wie im Oszilloskop; der Klang ändert sich daher mit der Maus: Fokuspunkt = voller Pegel, andere Punkte = gedämpft und kammgefiltert.

Im Oszilloskop zeigt ein gewählter Radiosender einen Ausschnitt des Streams (4-mal pro Sekunde aktualisiert) in den vier Kanälen und der Summe. Die Streams werden direkt im Browser abgespielt (sie müssen Cross-Origin-Zugriff erlauben); der Rai-Streamhost ist direkt eingetragen, weil dessen Redirect keine CORS-Header sendet.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | aktuelle Version (4 Mikrofone) |
| `index_3mics.html` | erste Version mit 3 Mikrofonen im gleichseitigen Dreieck (10 cm) |
| `index_backup_before_*.html` | Zwischenstände vor größeren Änderungen |
| `preview.jpg` | Vorschaubild (1200 × 630 px) für Link-Vorschauen (Open Graph, Twitter Card) |
| `README.md`, `README.de.md`, `README.it.md` | diese Beschreibung auf Englisch, Deutsch und Italienisch |

Die Backup-Dateien enthalten noch einen behobenen Fehler (siehe unten) und sind nur zum Vergleich gedacht.

## Geometrie und Konventionen

- Vier Mikrofone M1–M4 an den Ecken eines Quadrats, Seitenlänge einstellbar (2–100 cm, Standard 10 cm), Mittelpunkt im Ursprung.
- M1 unten links, M2 unten rechts, M3 oben rechts, M4 oben links; Koordinaten in cm, y nach oben.
- Schallgeschwindigkeit c = 343 m/s = 0,0343 cm/µs.
- Laufzeitdifferenz eines Paares: τᵢⱼ = tᵢ − tⱼ. Positives τᵢⱼ bedeutet: Mikrofon j hört das Signal zuerst.

## Bedienung

### Lineale (Laufzeitdifferenzen)

- Die Lineale liegen im aufklappbaren Block **Delay differences τ**. Zugeklappt zeigt seine Kopfzeile die drei freien Werte (τ12, τ23, τ34) und aktualisiert sie laufend.
- Sechs Lineale, eines pro Mikrofonpaar: τ12, τ23, τ34, τ13, τ24, τ14, jeweils in µs und als Wegdifferenz Δs in cm.
- Der Bereich jedes Lineals ist durch den Paarabstand begrenzt (|Δs| < Abstand).
- **keep consistent** (Standard): nur τ12, τ23, τ34 sind frei, die übrigen werden als Summen berechnet (z. B. τ14 = τ12 + τ23 + τ34). Dann schneiden sich alle sechs Hyperbeln in einem Punkt.
- Ohne Häkchen sind alle sechs Lineale frei; die Kurven treffen sich dann im Allgemeinen nicht mehr in einem Punkt.

### Ebene

- **Klicken oder Ziehen** auf der Ebene setzt die Quelle; alle Laufzeiten werden daraus berechnet und im Infokasten aufgelistet (Abstände r1–r4, Laufzeiten t1–t4, alle τ).
- **Mausrad, Zwei-Finger-Scroll, Trackpad-Pinch** zoomen um den Mauszeiger (0,5–80 px/cm). Auf Touchscreens zoomt ein Zwei-Finger-Pinch.
- **reset view** zentriert die Mikrofone wieder bei 16 px/cm.
- **Hover**: Ein Tooltip zeigt Position, Abstand zur Quelle, Dämpfung in dB und die Abstände zu allen Mikrofonen.

### Darstellungsoptionen

| Steuerelement | Wirkung |
|---|---|
| Mic spacing | Seitenlänge des Quadrats (2–100 cm) |
| dB colour range | oberes Ende der Farbskala (1–20 dB, Standard 6 dB) |
| animate wavefront | animierte Wellenfront von der Quelle; die Mikrofone blinken beim Eintreffen |
| show uncertainty area | mögliche Quellfläche bei Laufzeitfehlern |
| delay error ± | angenommener Fehler pro Laufzeitdifferenz (0–50 µs, Standard 10 µs) |
| show attenuation (dB) as colour | Farbkarte der Dämpfung |
| array focused on the source | Farbkarte zeigt die Array-Dämpfung (Delay-and-Sum) statt der reinen Abstandsdämpfung |
| signal frequency | 200 Hz – 10 kHz, mit Anzeige der Wellenlänge λ |
| broadband | mittelt über 0,5·f bis 1,5·f; die Bursts behalten ihre Breite von 0,5 s |
| Reset τ = 0 | setzt alle Laufzeitdifferenzen auf null |

### Oszilloskop (unten)

- Testsignal wird am Punkt unter dem Mauszeiger ausgesendet (die letzte Position bleibt erhalten und ist als „test point“ markiert).
- Vier Spuren M1–M4 (Farben wie die Mikrofon-Beschriftungen) mit Laufzeit und 1/r-Amplitude, darunter **SUM / 4** mit Spitzenwert und Dämpfung in dB.
- **signal shape**: kontinuierlicher Sinus, kontinuierliches Dreieck, Glocken-Burst (Gauß-Hüllkurve), Dreiecks-Burst (Dreieck-Hüllkurve).
- **apply steering delays**: jeder Kanal wird so verzögert, dass ein Puls vom Fokuspunkt in allen Kanälen gleichzeitig liegt (gelbe gestrichelte Linie). Ohne Häkchen sieht man die rohen Ankunftszeiten.

## Berechnungen

**Hyperbeln.** Für jedes Paar ist der Ort möglicher Quellen

  rᵢ − rⱼ = c · τᵢⱼ

ein Hyperbelast mit den Mikrofonen als Brennpunkten. Die Schnittpunkte werden numerisch bestimmt (Abtastung einer Kurve, Vorzeichenwechsel der anderen, Bisektion). Ein gemeinsamer Schnitt liegt vor, wenn der größte Restfehler gegenüber allen übrigen Kurven unter 0,15 cm liegt.

**Unsicherheitsfläche.** Ein Punkt gehört dazu, wenn für alle sechs Paare gilt

  |rᵢ − rⱼ − c · τᵢⱼ| ≤ c · Δτ

mit dem eingestellten Fehler Δτ. Die Fläche wird auf einem Raster von 3 px Zellen ausgezählt; reicht sie bis an den Rand der Ansicht, ist die Angabe eine Untergrenze („≥“).

**Abstandsdämpfung** (Kugelwelle): A = 20 · log₁₀(r / 1 cm).

**Array-Dämpfung** (Delay-and-Sum, fokussiert auf Punkt F, Signal aus Punkt P, Wellenzahl k = 2πf/c):

  A(P) = −20 · log₁₀( |Σₖ aₖ · e^(j·k·(rₖ(P) − rₖ(F)))| / Σₖ aₖ ),  aₖ = 1 / rₖ(P)

Im Breitbandmodus wird die Leistung über sechs Frequenzen zwischen 0,5·f und 1,5·f gemittelt.

**Oszilloskop.** Der dB-Wert ist die Dämpfung des Spitzenwerts der Summe. Beim kontinuierlichen Sinus stimmt er exakt mit der Farbkarte überein; bei Bursts und beim Dreieck (Obertöne 3f, 5f, …) weicht er davon ab.

## Physikalische Hinweise

- Die Keulenbreite folgt etwa λ / D (D = Apertur). Bei 10 cm Seitenlänge ist die Fokussierung unterhalb von ca. 1 kHz kaum wirksam.
- Ist der Mikrofonabstand größer als λ/2, entstehen Gitterkeulen (Spatial Aliasing); beim Quadrat erscheinen sie als gitterförmiges Muster.
- Größere Apertur, höhere Frequenz und Breitbandsignale verbessern den Fokus. Adaptive Verfahren (MVDR), nichtlineare Verarbeitung (PHAT) und gelernte Sprachtrennung, wie sie z. B. im MacBook eingesetzt werden, gehen über die hier gezeigte lineare Grenze hinaus.
- Beim MacBook liefert macOS nur ein bereits verarbeitetes Mono-Signal der eingebauten Mikrofone; für echte Mehrkanal-Messungen ist ein externes Mikrofon-Array nötig (z. B. ReSpeaker, miniDSP UMA-8).

## Behobene Fehler

- **Mikrofonabstand folgte anderen Reglern.** Seitenleiste und Abstandsregler hatten beide die id `side`; jeder Regler in der Seitenleiste setzte dadurch den Abstand auf seinen eigenen Wert (z. B. 3000 cm bei 3000 Hz), was ein quadratisches Gittermuster erzeugte. Der Regler heißt jetzt `sideLen`.
- **Hängendes Ziehen.** Ziehen auf der Ebene nutzt jetzt Pointer-Capture und kann nicht mehr „hängen bleiben“.

## Grenzen

- Zweidimensionales Modell: Mikrofone und Quelle liegen in einer Ebene, keine Reflexionen, keine Luftdämpfung, ideale Kugelstrahler und -empfänger.
- Farbkarte und Unsicherheitsfläche werden auf einem Pixelraster berechnet (2–4 px); bei starkem Herauszoomen wird die Flächenangabe gröber.
- Touch-Pinch ist implementiert, aber nur Mausrad und Trackpad-Pinch wurden getestet.
