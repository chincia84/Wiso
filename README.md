# WISO Finanz (Wine) – AppImage für Linux

Startet das Windows-Programm **WISO Haushaltsbuch 2024** unter Linux. Das AppImage bringt ein angepasstes Wine mit, richtet beim ersten Start alles Nötige ein und führt danach deinen eigenen WISO-Installer aus.

> **Inoffizielles Projekt.** Es besteht keine Verbindung zur Buhl Data Service GmbH. WISO ist eine Marke des jeweiligen Inhabers. Dieses Projekt enthält **weder das WISO-Programm noch den Installer oder eine Garantie-Nummer**. Du brauchst beides selbst.

## Funktionen

- Eigenes Wine 11.0, eine Wine-Installation auf dem System ist nicht nötig
- Automatische Ersteinrichtung mit .NET Framework 4.8, Schriften und Gecko
- Korrekturen an Wine, ohne die das WISO-Setup nicht durchläuft ([Details](#anpassungen-an-wine))
- Verknüpfung auf dem Desktop und im Startmenü, mit dem Symbol aus deiner WISO-Installation
- Auswahl beim Start, wenn mehrere WISO-Versionen installiert sind
- Automatisches Maximieren des WISO-Fensters unter KDE Plasma

## Voraussetzungen

- Linux auf einem 64-Bit-PC (x86_64) mit grafischer Oberfläche
- Der WISO-Installer für Windows, zum Beispiel `WISOFinanz2024.exe`
- Eine gültige Garantie-Nummer
- Internetverbindung für die Ersteinrichtung
- Einige GB freier Speicherplatz
- `curl` sowie `kdialog` (KDE) oder `zenity` (GNOME) für die Dialoge

Erprobt auf **Bazzite mit KDE Plasma**. Andere Distributionen sind nicht getestet.

## Installation

1. Lade `WISO_Finanz_Wine-x86_64.AppImage` unter **Releases** herunter.
2. Lege die Datei an einen festen Platz, zum Beispiel `~/Applications`. Die Verknüpfung merkt sich diesen Ort.
3. Lege den WISO-Installer in denselben Ordner oder in deinen Download-Ordner.
4. Starte das AppImage, **ohne `sudo`**:

   ```bash
   cd ~/Applications
   chmod +x WISO_Finanz_Wine-x86_64.AppImage
   ./WISO_Finanz_Wine-x86_64.AppImage
   ```

5. Die Ersteinrichtung dauert etwa 10 bis 30 Minuten. Fragt Wine nach Gecko, klicke auf **Installieren**.
6. Gib im WISO-Setup deine Garantie-Nummer ein. **Ändere dabei nicht die Größe des Setup-Fensters**, sonst wird der Inhalt nicht mehr richtig angezeigt.

Danach startest du WISO über die Verknüpfung oder per Doppelklick auf das AppImage.

## Optionen

| Option | Wirkung |
| --- | --- |
| *(keine)* | WISO starten, beim ersten Mal einrichten |
| `--setup [Datei.exe]` | Installer ausführen, zum Beispiel für eine neue Jahresversion |
| `--verknuepfung` | Verknüpfung auf Desktop und im Startmenü (neu) anlegen |
| `--liste` | Installierte WISO-Versionen anzeigen |
| `--winecfg` | Wine-Einstellungen öffnen |
| `--winetricks ...` | Winetricks in dieser Umgebung aufrufen |
| `--wine ...` | Windows-Programm in dieser Umgebung starten |
| `--beenden` | Hängengebliebenes WISO beenden |
| `--neu` | Neu beginnen, die alte Umgebung wird umbenannt und bleibt erhalten |
| `--version` | Version des AppImage anzeigen |
| `--hilfe` | Hilfe anzeigen |

### Umgebungsvariablen

| Variable | Wirkung |
| --- | --- |
| `WISO_HOME` | Anderer Ordner für Umgebung und Protokolle |
| `WISO_MAXIMIEREN=0` | Automatisches Maximieren unter KDE abschalten |
| `WISO_NET=mono` | Wine-Mono statt .NET 4.8 verwenden (nur zum Testen) |

## Neue WISO-Version installieren

Sichere vorher deine Daten. Neue Versionen können die Datenbank so umwandeln, dass ältere sie nicht mehr öffnen.

```bash
./WISO_Finanz_Wine-x86_64.AppImage --setup ~/Downloads/NEUER_INSTALLER.exe
```

Getestet wurde bisher nur der Installer von 2024. Neuere Versionen können weitere Windows-Bausteine benötigen.

## Daten und Sicherung

Die Windows-Umgebung liegt in `~/.local/share/wiso-finanz-wine`. So sicherst du sie:

```bash
./WISO_Finanz_Wine-x86_64.AppImage --beenden
cp -a ~/.local/share/wiso-finanz-wine ~/wiso-sicherung
```

Deine Datenbank (`.mgz`) kann auch außerhalb liegen, zum Beispiel unter „Dokumente“. Sichere sie dann zusätzlich.

## Probleme lösen

<details>
<summary><strong>„Befehl nicht gefunden“ oder nichts passiert</strong></summary>

Die Datei ist vermutlich nicht ausführbar oder heißt anders, etwa mit `(1)` im Namen:

```bash
ls -l WISO*
chmod +x WISO_Finanz_Wine-x86_64.AppImage
```
</details>

<details>
<summary><strong>Fenster ist abgeschnitten</strong></summary>

Klicke in WISO und drücke **Meta + Bild auf**. Unter KDE geschieht das normalerweise automatisch.
</details>

<details>
<summary><strong>Schrift ist unscharf</strong></summary>

Schriftglättung einschalten und die Vergrößerung auf 100 % stellen:

```bash
./WISO_Finanz_Wine-x86_64.AppImage --beenden
./WISO_Finanz_Wine-x86_64.AppImage --winetricks fontsmooth=rgb
./WISO_Finanz_Wine-x86_64.AppImage --wine reg add "HKCU\Control Panel\Desktop" /v LogPixels /t REG_DWORD /d 96 /f
./WISO_Finanz_Wine-x86_64.AppImage --beenden
```
</details>

<details>
<summary><strong>Bild flackert</strong></summary>

WISO ohne Grafikkarte zeichnen lassen. Das kann helfen, macht Animationen aber eventuell träger:

```bash
./WISO_Finanz_Wine-x86_64.AppImage --beenden
./WISO_Finanz_Wine-x86_64.AppImage --wine reg add "HKCU\Software\Microsoft\Avalon.Graphics" /v DisableHWAcceleration /t REG_DWORD /d 1 /f
./WISO_Finanz_Wine-x86_64.AppImage --beenden
```
</details>

<details>
<summary><strong>Verknüpfung startet nicht mehr</strong></summary>

Das AppImage wurde verschoben oder umbenannt. Lege die Verknüpfung neu an:

```bash
./WISO_Finanz_Wine-x86_64.AppImage --verknuepfung
```
</details>

### Fehler melden

Hilfreich sind die Ausgabe von `--version`, deine Distribution und diese Protokolle:

- `~/.local/share/wiso-finanz-wine/einrichtung.log`
- `~/.local/share/wiso-finanz-wine/programm.log`

**Entferne vorher persönliche Daten.** Veröffentliche keine Garantie-Nummer, keine Kontodaten und keine Screenshots, auf denen sie zu sehen sind.

## Bekannte Einschränkungen

- Der Bankabruf (Onlinebanking) ist nicht getestet.
- Das Installieren von Updates aus WISO heraus ist nicht getestet.
- Das Setup-Fenster zeigt einzelne Bilder nicht an. Das hat keine Auswirkung auf die Installation.
- Das automatische Maximieren funktioniert nur unter KDE Plasma.

## Anpassungen an Wine

Das WISO-Setup scheitert mit unverändertem Wine 11.0 an mehreren Stellen. Der Patch ändert nur Wine, nicht das WISO-Programm:

| Modul | Problem | Korrektur |
| --- | --- | --- |
| `mshtml` | Häkchen bei den Lizenzbedingungen wird nicht erkannt | Schnittstelle `IHTMLOptionButtonElement` ergänzt |
| `ieframe` | Setup wartet endlos, wenn die erste Seite nicht lädt | Fehlerseite wird geladen und das Laden als abgeschlossen gemeldet |
| `urlmon` | Download scheitert bei Adressen ohne Dateiendung | Endung wird nur im letzten Teil der Adresse gesucht, zu kleine Puffergröße wird toleriert |
| `msi` | Endlosschleife zu Beginn der Installation | Meldungen ohne Datensatz erhalten eine leere Kennung |

Der vollständige Patch steckt im AppImage und lässt sich so entpacken:

```bash
./WISO_Finanz_Wine-x86_64.AppImage --appimage-extract 'usr/share/doc/*'
```

Er liegt danach unter `squashfs-root/usr/share/doc/wine-11.0-wiso-setup.patch`.

## Lizenzen

| Bestandteil | Lizenz |
| --- | --- |
| [Wine](https://www.winehq.org/) 11.0, mit Änderungen (siehe oben) | LGPL 2.1 oder neuer |
| [Winetricks](https://github.com/Winetricks/winetricks) | LGPL 2.1 |
| cabextract | GPL |
| libmspack | LGPL 2.1 |

Die Wine-Basis stammt aus den [Wine-Builds von Kron4ek](https://github.com/Kron4ek/Wine-Builds). .NET Framework, WebView2 und die Microsoft-Schriften sind nicht enthalten. Sie werden bei der Einrichtung heruntergeladen und unterliegen den Bedingungen von Microsoft.

Die Nutzung erfolgt auf eigene Gefahr und ohne Gewährleistung.
