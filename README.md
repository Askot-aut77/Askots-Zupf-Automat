# 🎧 Askot´s Zupf-Automat

Ein schlankes Windows-Tool zur Audio-gesteuerten Tastenautomatisierung. Das Programm überwacht den Sound deines Wiedergabegeräts oder gezielt einer einzelnen Anwendung aus dem Windows-Lautstärkemixer und löst bei Überschreiten einer einstellbaren Lautstärkeschwelle automatisch einen Tastendruck aus.

Ideal geeignet für **Angeln in Spielen** (z. B. *World of Warcraft*, *Minecraft*, *New World*, *Valheim*, *Stardew Valley*) oder andere wiederholende Aufgaben, die auf ein akustisches Signal reagieren.

---

## ✨ Funktionen

* **Gezielte Audio-Überwachung:**
  * Überwachung des gesamten Wiedergabegeräts (Headset/Lautsprecher) oder gezielt einer einzelnen App aus dem Windows-Lautstärkemixer.
  * Erweiterte Soundeinstellungen im Menü für zusätzliche Audioquellen und offene Fenster-Anwendungen.
  * Live-Pegelanzeige mit Peak-Linie, einstellbarer Verstärkung (10 % – 1000 %) und Auslöse-Schwelle.
* **Angel einholen & Automatik-Ablauf:**
  * Frei wählbare Auslöse-Taste mit Echtzeit-Anzeige der gemessenen Reaktionszeit in Millisekunden.
  * Optionaler 2. Tastendruck (z. B. zum direkten erneuten Auswerfen nach dem Einholen) mit einstellbarer Verzögerung.
  * **Notfall-Wurf:** Löst automatisch aus, falls 1 Minute lang kein Biss/Geräusch erkannt wurde.
  * **Auto-Stopp:** Optionales Limit nach einer festgelegten Anzahl an Auslösungen.
* **Menschliche Reaktionen:**
  * Zufällige Reaktionszeit (50 – 800 ms) sowie zufällige Schwankungen (bis ±20 %) bei Tastendruck-Dauer und Anti-AFK-Intervall.
* **Anti-AFK-Timer:**
  * Drückt in wählbaren Abständen (4 – 15 Minuten) eine zweite Taste (z. B. Leertaste), wartet 1,5 Sekunden und wirft anschließend automatisch neu aus.
* **Zeit-Limit & PC-Shutdown:**
  * Schließt nach Ablauf einer einstellbaren Zeit (1:00 bis 5:00 Stunden im 15-Minuten-Takt) das Spiel (`Alt+F4`) und fährt den PC mit 60 Sekunden Vorwarnung (inkl. Abbruch-Option) herunter.
* **Komfort-Funktionen:**
  * Speichert alle gewählten Einstellungen automatisch in `askots_zupf_automat_config.json`.
  * **Immer im Vordergrund** direkt über das 3-Striche-Menü (`☰`) zuschaltbar.
  * Dark Mode & Light Mode sowie Umschaltung zwischen **Deutsch** und **Englisch**.
  * Integrierter Auto-Updater über GitHub Releases sowie Link für den manuellen Download, falls das automatische Update einmal nicht greift.

---

## 🚀 Verwendung

1. Lade die aktuelle `Askots_Zupf-Automat_vX.XX.exe` unter **[Releases](../../releases)** herunter und starte sie (falls das automatische Update einmal nicht funktioniert, öffnet der GitHub-Eintrag im `☰`-Menü direkt die Releases-Seite zum manuellen Download).
2. Wähle oben dein **Wiedergabegerät** (oder gezielt das laufende Spiel aus dem Lautstärkemixer).
3. Passe **Empfindlichkeit** und **Auslöse-Schwelle** an, sodass nur das gewünschte Geräusch (z. B. das Plätschern beim Biss) die blaue Linie überschreitet.
4. Lege deine Taste zum **Angel einholen** fest (Standard: `E`).
5. Klicke auf **START (Auslöser scharf schalten)** und wechsle ins Spiel.

---

## ☕ Unterstützung

Wenn dir das Tool hilft oder Zeit spart, kannst du gerne einen Fisch auf **[Ko-fi](https://ko-fi.com/askot98294)** dalassen.
