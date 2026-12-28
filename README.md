# Nova CAD – Downloads & Feedback

Volumen-CAD für Mac, Windows, Linux, iPad und Browser – mit Gewinden, Schrauben-Datenbank, STEP/STL/3MF, „An Slicer senden“, Druck-Assistent, technischen Zeichnungen (PDF/DXF), Kanten-Auswahl, Beziehungen und Render-Studio.
Von **Dominik Marks · Design.addicted** · <https://cad.designaddicted.de>

## ⬇️ Herunterladen
**[Neueste Version](../../releases/latest)** – unter „Assets“:
| Datei | für |
|---|---|
| `Nova-CAD-x.y.z-mac-arm64.zip` | Mac mit Apple-Chip (M1–M4), macOS 12+ |
| `Nova-CAD-x.y.z-mac-x64.zip` | Mac mit Intel, macOS 12+ |
| `Nova-CAD-x.y.z-win-x64.zip` | Windows 10/11, 64 Bit |
| `Nova-CAD-x.y.z-linux-x64.AppImage` | Linux x64 (Ubuntu, Debian, Fedora …) |

Jede Datei kommt direkt aus diesem Release. Prüfsummen stehen in `SHA256SUMS.txt` – vergleichen mit `shasum -a 256 Datei` (Mac/Linux) oder `certutil -hashfile Datei SHA256` (Windows).

Im Browser ohne Installation – und auf dem **iPad** als App: <https://cad.designaddicted.de/app/>

## 🍎 Mac installieren
1. Zip öffnen → im Ordner **Downloads** liegt **Nova CAD.app**.
2. Einmal im **Terminal** einfügen (die App ist nicht bei Apple registriert, sonst meldet macOS „beschädigt“):
   ```bash
   xattr -cr ~/Downloads/"Nova CAD.app"
   codesign --force --deep -s - ~/Downloads/"Nova CAD.app"
   ```
3. Doppelklick auf Nova CAD → „In den Programme-Ordner verschieben?“ bestätigen.

## 🪟 Windows installieren
1. Zip mit Rechtsklick → **Alle extrahieren …** (z. B. nach *Dokumente*).
2. Im Ordner **Nova CAD** auf **Nova CAD.exe** doppelklicken.
3. Bei „Der Computer wurde durch Windows geschützt“: **Weitere Informationen → Trotzdem ausführen**.

## 🐧 Linux starten
```bash
chmod +x ~/Downloads/Nova-CAD-*-linux-x64.AppImage
~/Downloads/Nova-CAD-*-linux-x64.AppImage
```
Fehlt `libfuse2`: `sudo apt install libfuse2` (Ubuntu 22.04) bzw. `libfuse2t64` (Ubuntu 24.04).

## 📱 iPad mit Apple Pencil
1. In **Safari** <https://cad.designaddicted.de/app/> öffnen.
2. **Teilen → Zum Home-Bildschirm → Hinzufügen**.
3. Startet im Vollbild, läuft offline. Pencil zeichnet, Finger drehen/zoomen, 2 Finger tippen = Rückgängig, 3 Finger = Wiederholen. Exporte über das Teilen-Menü (Bambu Handy, Dateien, AirDrop).

## ⌨️ Tastenkürzel zum Ausdrucken
[![Nova CAD Tastenkürzel](docs/tastenkuerzel.jpg)](docs/Nova-CAD-Tastenkuerzel.pdf)

**[PDF herunterladen (A4 quer)](docs/Nova-CAD-Tastenkuerzel.pdf)** – unter Windows gilt Strg statt ⌘.

## 🔄 Updates
Kommen automatisch: In der App erscheint oben ein goldener Knopf **„Update x.y.z“** – Klick, fertig.
Sofort prüfen: auf die Versionsnummer oben links klicken.

## 🐞 Fehler melden & Wünsche
- In der App: **Feedback** (oben) – füllt Version und System automatisch aus.
- Oder hier: **[Neues Issue](../../issues/new/choose)** → „Fehler melden“ oder „Wunsch / Idee“.

Hilfreich: Was hast du gemacht? Was hast du erwartet? Screenshot oder Projektdatei (`.novacad.json`) einfach ins Issue ziehen.
