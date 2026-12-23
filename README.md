# Nova CAD – Downloads & Feedback

Volumen-CAD für Mac, Windows und Browser – mit Gewinden, Schrauben-Datenbank, STEP/STL, Kanten-Auswahl, Beziehungen und Render-Studio.
Von **Dominik Marks · Design.addicted** · <https://cad.designaddicted.de>

## ⬇️ Herunterladen
**[Neueste Version](../../releases/latest)** – unter „Assets“:
| Datei | für |
|---|---|
| `Nova-CAD-x.y.z-mac-arm64.zip` | Mac mit Apple-Chip (M1–M4), macOS 12+ |
| `Nova-CAD-x.y.z-mac-x64.zip` | Mac mit Intel, macOS 12+ |
| `Nova-CAD-x.y.z-win-x64.zip` | Windows 10/11, 64 Bit |

Im Browser ohne Installation: <https://cad.designaddicted.de/app/>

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
