# 🎧 Askot´s Zupf-Automat

Ein schlankes Windows-Tool zur Audio-gesteuerten Tastenautomatisierung. Das Programm überwacht den Sound deines Wiedergabegeräts oder gezielt einer einzelnen Anwendung aus dem Windows-Lautstärkemixer und löst bei Überschreiten einer einstellbaren Lautstärkeschwelle automatisch einen Tastendruck aus.

Das Programm ist **rein für Singleplayer-Spiele und lokale Anwendungen** gedacht, die auf ein akustisches Signal reagieren.

---

## ⚠️ Hinweis & Haftungsausschluss

* **Nur für Singleplayer / Nicht für WoW:** Dieses Tool ist ausschließlich für **Singleplayer-Spiele** und lokale Test- oder Komfort-Szenarien konzipiert. In **World of Warcraft (WoW)** sowie in anderen Online- oder Multiplayer-Spielen, deren Regeln oder Nutzungsbedingungen Automatisierung verbieten, ist der Einsatz **nicht erlaubt**.
* **Nutzung auf eigenes Risiko:** Die Verwendung dieses Programms erfolgt ausschließlich auf eigene Gefahr und Verantwortung.
* **Keine Haftung:** Der Entwickler übernimmt keinerlei Haftung für etwaige Schäden, Kontosperrungen (Bans) oder sonstige Konsequenzen, die durch die Nutzung der Software entstehen.
* **Eigenverantwortlicher Einsatz:** Wie, wo und in welchem Zusammenhang das Programm eingesetzt wird, liegt außerhalb des Einflussbereichs des Entwicklers und lässt sich von mir nicht steuern oder beeinflussen. Bitte prüfe vor der Verwendung selbstständig, ob der Einsatz eines solchen Tools in der jeweiligen Anwendung oder Umgebung erlaubt ist.

---

## ✨ Funktionen

* **Gezielte Audio-Überwachung:**
  * Überwachung des gesamten Wiedergabegeräts (Headset/Lautsprecher) oder gezielt einer einzelnen App aus dem Windows-Lautstärkemixer.
  * Erweiterte Soundeinstellungen im Menü für zusätzliche Audioquellen und offene Fenster-Anwendungen.
  * Live-Pegelanzeige mit Peak-Linie, einstellbarer Verstärkung (10 % – 1000 %) und Auslöse-Schwelle.
* **Automatik-Ablauf & Auslöse-Taste:**
  * Frei wählbare Auslöse-Taste mit Echtzeit-Anzeige der gemessenen Reaktionszeit in Millisekunden.
  * Optionaler 2. Tastendruck mit einstellbarer Verzögerung.
  * **Notfall-Auslösung:** Löst automatisch aus, falls 1 Minute lang kein Signal/Geräusch erkannt wurde.
  * **Auto-Stopp:** Optionales Limit nach einer festgelegten Anzahl an Auslösungen.
* **Variable Zeitsteuerung:**
  * Zufällige Reaktionszeit (50 – 800 ms) sowie zufällige Schwankungen (bis ±20 %) bei Tastendruck-Dauer und Timer-Intervall.
* **Intervall-Timer:**
  * Drückt in wählbaren Abständen (4 – 15 Minuten) eine zweite Taste (z. B. Leertaste), wartet 1,5 Sekunden und löst anschließend erneut die Haupttaste aus.
* **Zeit-Limit & PC-Shutdown:**
  * Schließt nach Ablauf einer einstellbaren Zeit (1:00 bis 5:00 Stunden im 15-Minuten-Takt) die aktive Anwendung (`Alt+F4`) und fährt den PC mit 60 Sekunden Vorwarnung (inkl. Abbruch-Option) herunter.
* **Komfort-Funktionen:**
  * Speichert alle gewählten Einstellungen automatisch in `askots_zupf_automat_config.json`.
  * **Immer im Vordergrund** direkt über das 3-Striche-Menü (`☰`) zuschaltbar.
  * Dark Mode & Light Mode sowie Umschaltung zwischen **Deutsch** und **Englisch**.
  * Integrierter Auto-Updater über GitHub Releases sowie Link für den manuellen Download, falls das automatische Update einmal nicht greift.

---

## 🚀 Verwendung

1. Lade die aktuelle `Askots_Zupf-Automat_vX.XX.exe` unter **[Releases](../../releases)** herunter und starte sie (falls das automatische Update einmal nicht funktioniert, öffnet der GitHub-Eintrag im `☰`-Menü direkt die Releases-Seite zum manuellen Download).
2. Wähle oben dein **Wiedergabegerät** (oder gezielt die gewünschte Anwendung aus dem Lautstärkemixer).
3. Passe **Empfindlichkeit** und **Auslöse-Schwelle** an, sodass nur das gewünschte Geräusch die blaue Linie überschreitet.
4. Lege deine gewünschte **Auslöse-Taste** fest (Standard: `E`).
5. Klicke auf **START (Auslöser scharf schalten)**.

---

## ☕ Unterstützung

Wenn dir das Tool hilft oder Zeit spart, kannst du gerne einen Fisch auf **[Ko-fi](https://ko-fi.com/askot98294)** dalassen.

