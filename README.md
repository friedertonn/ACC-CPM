# ACC-CPM
Assemblercode von ACC-CPM für den AC1-2010

ACC-CPM ist ein CP/M V2.2 kompatibles Betriebssystem und wurde vom **A**mateur-**C**omputer-**C**lub Berlin für den AC1 entwickelt.
Es besteht aus CCP, BDOS und BIOS.
Das BIOS ist modular aufgebaut und in diesem Repository an die Hardware des AC1-2010 angepasst.
Es benötigt eine Präzitronic RAM-Disk und eine FDC-Karte mit *double sided, double density* Diskettenlaufwerk.
Der CCP beginnt auf Adresse 0D000h, die Startadresse ist 0E600h.

Für den CCP und das BDOS wurden CP/A-Assemblerdateien von Volker Pohlers verwendet:
https://hc-ddr.hucki.net/wiki/doku.php/cpm/cpa

Im BIOS wurden Änderungen vorgenommen:
- Automatische Erkennung der RAM-Disk-Größe: 256 / 512 / 1024 / 2048 KByte
- Es werden 2 phys. Diskettenlaufwerke unterstützt: B: 780 / 800 KByte, C: 800 KByte
- Umschalten des Diskettenlaufwerks B: auf 780 / 800 KByte mit "DISK"
- Der Floppy-Treiber kann im BIOS auskommentiert werden, der CCP beginnt dann bei 0E000h
- Interrupt-Vektortabelle für Anwenderprogramme von 0xFF90 bis 0xFF9F

Das Assemblieren des Quellcodes erfolgt mit SUBMIT.COM:
```
SUBMIT BIOS
```

Kompilierte Binärdateien sind im Verzeichnis https://github.com/friedertonn/ACC-CPM/releases abgelegt.

**ACCPM.Z80** ist die Standard-Version und wird aus dem AC1-Monitor mit dem Befehl J E600 gestartet.
Sie setzt voraus, dass in der RAM-Disk oder auf den Disketten bereits Dateien gespeichert sind.
```
J E600
```

**ACCPM-FC.Z80** ist die Version mit eingebauten FileCommander. 
Diese Version kann verwendet werden, um benötigte Dateien vom USB-Stick zu laden. 
```
J E600
SAVE 90 FC.COM
FC
```

**ACCPM-RD.Z80** ist eine Minimal-Version ohne Unterstützung von Floppy-Laufwerken. Die Größe des TPA beträgt hier 56KByte.
```
J F600
```

Die Programme **FORMATB.COM** und **FORMATC.COM** können zum Formatieren der Disketten verwendet werden.

Nachfolgend ein Bildschirmcopy von ACC-CPM im JKCEMU:

![Bildschirmcopy von ACC-CPM](https://github.com/friedertonn/ACC-CPM/blob/main/Fotos/ACC-CPM.png?raw=true)
