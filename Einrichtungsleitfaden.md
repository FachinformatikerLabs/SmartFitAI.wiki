# Einrichtungsleitfaden für SmartFitAI

Willkommen beim SmartFitAI-Projekt! Dieser Leitfaden wird dir dabei helfen, dein System für die Entwicklung mit SmartFitAI einzurichten.

## Voraussetzungen
Stelle sicher, dass du Python 3.8 oder höher installiert hast. Du kannst die aktuelle Version von Python auf der [offiziellen Webseite](https://www.python.org/downloads/) herunterladen und installieren.

## Repository klonen
Öffne ein Terminal oder eine Eingabeaufforderung und führe die folgenden Schritte aus:
1. Navigiere zu dem Ordner, in dem du das Projekt speichern möchtest.
2. Klone das Repository:
   ```
   git clone https://github.com/FachinformatikerLabs/SmartFitAI.git
   ```
3. Wechsle in das neu erstellte Verzeichnis `SmartFitAI`:
   ```
   cd SmartFitAI
   ```

## Kivy installieren
Kivy ist ein Open-Source Python-Framework für die Entwicklung von Multitouch-Anwendungen. Es ist plattformübergreifend und unterstützt Windows, MacOS und Linux. Führe die folgenden Schritte aus, um Kivy zu installieren:

1. Aktualisiere pip auf die neueste Version:
   ```
   python -m pip install --upgrade pip
   ```
2. Installiere die Abhängigkeiten für Kivy (für Windows):
   ```
   python -m pip install docutils pygments pypiwin32 kivy.deps.sdl2 kivy.deps.glew
   python -m pip install kivy.deps.gstreamer
   ```
   Für MacOS und Linux sind die Abhängigkeiten in der Regel über die Standardpakete verfügbar oder werden mit Kivy zusammen installiert.
3. Installiere Kivy:
   ```
   python -m pip install kivy
   ```

## App starten
Um die App zu starten, führe die `main.py` Datei aus:
```
python main.py
```
Dein Standard-Webbrowser sollte sich öffnen und die Kivy-App anzeigen.

## Fehlerbehebung
Solltest du Probleme bei der Installation von Kivy oder beim Start der App haben, konsultiere bitte die [offizielle Kivy-Dokumentation](https://kivy.org/doc/stable/gettingstarted/installation.html) für detaillierte Installationsanweisungen und Fehlerbehebung.

## Unterstützung
Bei weiteren Fragen oder Problemen eröffne bitte ein Issue im GitHub-Repository oder kontaktiere das Entwicklerteam direkt.

Happy Coding 👨‍💻!