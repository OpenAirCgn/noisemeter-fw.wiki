# Plans for the Noise Summit 2020 OpenNoise Barcamp Extravaganza!

## Date & Location

31.1.2020 starting at noon (12:00)

Core times: noon to 18:00


[Zukunftslabor der Stadt Koeln](https://www.stadt-koeln.de/leben-in-koeln/veranstaltungen/daten/27006/index.html) aka Zula

```
Bürgeramt Innenstadt
Ludwigstraße 8
50667 Köln - Altstadt/Nord
```

## Agenda
Event language is German or English, depending on the preferences of the participants.

This is a barcamp style event, all times are liable to change, all participants can an should help to set the agenda. There will be a planing and introduction round where the events of the afternoon are discussed.

- 12:00 doors open
- 12:30 Short Introduction by the Organisors
- 12:45 Introduction of the participants and collecting talks, workshops ... Barcamp planning
- ...
- 13:15 Lecture: Special Guest: Stuttgart's Experience Measuring Noise 'Erfahrungen aus Stuttgart bei der Entwicklung eines Lärmsensors'
- ~13:30: Start of participant's talks and workshops
- ...
- 18:00 Finish

## Suggested Talks and Workshops

This will be a Barcamp style event. Meaning schedule of talks and presentations (if any) will be self organizing. If your are interested in a talk, discussion, round table, etc. feel free to make suggestions below:

### Toolchain Hands-On 
(Press Every Key)

OpenNoise-Hardware und Software sind Open Source. Zur Programmierung des Boards wird lediglich das OpenNoise-Board, ein Rechner, ein Mikro-USB-Kabel und etwas quelloffene Software benötigt. Wir setzen gemeinsam eure Rechner auf, sodass ihr mit der Programmierung des Boards loslegen könnt.

Bitte mitbringen / vorher herunterladen, falls nicht vorhanden:

- Mikro-USB-Kabel
- GNU make: https://www.gnu.org/software/make/
- gcc-arm-none-eabi toolchain: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads
- dfu-util: http://dfu-util.sourceforge.net
- Nicht notwendig, aber nice to have: STM32CubeMX


### OpenNoise Hardware
(Press Every Key)

Das OpenNoise-Board ist ein kleines, kostengünstiges, energiesparendes aber trotzdem recht leistungsfähiges Gerät zur Klangmessung und -verarbeitung. Es ist vielseitig einsetzbar. Wir werden in einem kleinen Rundumschlag die Hardware vorstellen. Wir erklären, welche Teile das Board hat und wozu sie gut sein können.

### OpenNoise Firmware
(Press Every Key)

Die Firmware des OpenNoise-Boards macht aus einem Microcontroller und einem Mikrofon ein Messgerät für Lautstärke. In der Firmware wird Peripherie angesteuert, Klang digitalisiert, gefiltert, analysiert und die Ergebnisse bereitgestellt. Sie ist minimalistisch in Embedded C implementiert. Wir geben einen kleinen Überblick, was sie tut, wie sie das macht und zeigen, wie man sie ändern kann.

### Crashkurs Audioverarbeitung
(Press Every Key)

“Lautstärke” klingt einfach, aber hinter Lautstärkemessung stecken einige knifflige Konzepte und Mechanismen. dB? dBSPL? dBA? dBC? RMS? FIR? IIR? Biquad? Sagt dir nichts? Kein Problem! Wir geben einen Einstieg in die Welt der Lautstärkemessung und der dazu passenden digitalen Signalverarbeitung.

### Ausblick Audiomessung
(Oklab/CodeForCologne)
Kontinuierliche Audiomessungen bieten eine Vielzahl an Möglichkeiten Daten aus unserer Umgebung zu erfassen. Wir geben einen kleinen Einblick, was aktuell alles gemessen wird und was damit gemacht werden kann. 


