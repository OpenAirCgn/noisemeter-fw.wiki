# Plans for the Noise Summit 2020 OpenNoise Barcamp Extravaganza!

## Date

31.1.2020 starting in the early afternoon, venue will be available until 21:00, but core times remain TBD, roughly noon to 18:00

## Location

[Zukunftslabor der Stadt Koeln](https://www.stadt-koeln.de/leben-in-koeln/veranstaltungen/daten/27006/index.html) aka Zula

## Teilnehmer
(anzusprechen)
- HB aus Stuttgart, ethoma.de, luftdaten.info
- Ghent einladen?
- JK Hack.Institute (spreaden)
- Kalk.Space
- OKN Mafia, Slack, Meetup, Twitter -> WEB
- School of AI, C4, Dingfabrik...
- Dirk B -> Koeln Verteiler, Presse, StdBib
- Devhouse

## Todos
- Potentieller Teilnehmerzahl abschätzen (max 40, realistisch 10)
- Essen, Trinken organisieren
- "spreaden", see above
- Zugang zum Zula klären, wie, wo, wann, wie lange, Schlüsselübergabe, etc.
- Alternative zur Abkürzung "Zula" etablieren
- Todos zuweisen, terminieren
- Boards löten (PEK)

## Vorträge

This will be a Barcamp style event. Meaning schedule of talks and presentations (if any) will be self organizing. If your are interested in a talk, discussion, round table, etc. feel free to make suggestions below:

### Toolchain Hands-On 

(Press Every Key)

OpenNoise-Hardware und Software sind Open Source. Zur Programmierung des Boards wird lediglich das OpenNoise-Board, ein Rechner, ein Mikro-USB-Kabel und etwas quelloffene Software benötigt. Wir setzen gemeinsam eure Rechner auf, sodass ihr mit der Programmierung des Boards loslegen könnt.

Bitte mitbringen / vorher herunterladen, falls nicht vorhanden:
Mikro-USB-Kabel
GNU make: https://www.gnu.org/software/make/
gcc-arm-none-eabi toolchain: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads
dfu-util: http://dfu-util.sourceforge.net
Nicht notwendig, aber nice to have: STM32CubeMX


### OpenNoise Hardware
(Press Every Key)

Das OpenNoise-Board ist ein kleines, kostengünstiges, energiesparendes aber trotzdem recht leistungsfähiges Gerät zur Klangmessung und -verarbeitung. Es ist vielseitig einsetzbar. Wir werden in einem kleinen Rundumschlag die Hardware vorstellen. Wir erklären, welche Teile das Board hat und wozu sie gut sein können.

### OpenNoise Firmware
(Press Every Key)

Die Firmware des OpenNoise-Boards macht aus einem Microcontroller und einem Mikrofon ein Messgerät für Lautstärke. In der Firmware wird Peripherie angesteuert, Klang digitalisiert, gefiltert, analysiert und die Ergebnisse bereitgestellt. Sie ist minimalistisch in Embedded C implementiert. Wir geben einen kleinen Überblick, was sie tut, wie sie das macht und zeigen, wie man sie ändern kann.

### Crashkurs Audioverarbeitung
(Press Every Key)

“Lautstärke” klingt einfach, aber hinter Lautstärkemessung stecken einige knifflige Konzepte und Mechanismen. dB? dBSPL? dBA? dBC? RMS? FIR? IIR? Biquad? Sagt dir nichts? Kein Problem! Wir geben einen Einstieg in die Welt der Lautstärkemessung und der dazu passenden digitalen Signalverarbeitung.


