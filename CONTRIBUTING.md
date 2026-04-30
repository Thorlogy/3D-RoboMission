# Mitwirken an 3D-RoboMission 🤖✨

Vielen Dank für dein Interesse an diesem Projekt! Wir freuen uns über jede Hilfe, sei es durch Bug-Reports, neue Quest-Ideen oder Verbesserungen am Code.

## 🛠 Architektur-Überblick
Das Projekt ist modular aufgebaut, um Erweiterungen so einfach wie möglich zu machen:
- `js/app/mission/mission-blocks.js`: Hier werden neue Blockly-Blöcke definiert.
- `js/app/mission/mission-interpreter.js`: Der AST-Parser, der Blöcke in ausführbare Logik umwandelt (ohne `eval()`).
- `js/app/mission/mission-sim3d.js`: Die Three.js & Cannon-ES Simulation (Physik, Roboter-Modelle, Welt-Objekte).
- `js/app/mission/mission-app.js`: Koordiniert UI, Blockly und Simulation.

## 🚀 Erste Schritte
1. Forke das Repository.
2. Klone es lokal.
3. Öffne `index.html` in deinem Browser (kein Build-Prozess notwendig!).
4. Erstelle einen Pull Request mit deinen Änderungen.

## 🛡 Sicherheit & Stil
- Vermeide `eval()` oder andere unsichere Praktiken.
- Nutze `use strict` in allen neuen Dateien.
- Dokumentiere neue Funktionen im Code.

Wir freuen uns auf deine Beiträge!
