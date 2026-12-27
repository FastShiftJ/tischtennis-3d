# Tischtennis 3D

Ein 3D-Tischtennisspiel für den Browser, gebaut mit [Three.js](https://threejs.org).

![Startbildschirm mit Menü, Tisch und zwei Spielfiguren in einer Turnhalle](screenshot.jpg)

## Spielen

`index.html` im Browser öffnen. Es gibt keinen Build-Schritt. Three.js und die Schriften werden aus dem Internet geladen.

## Steuerung

| Aktion | Eingabe |
|---|---|
| Schläger bewegen | Maus, Finger, Pfeiltasten oder WASD |
| Aufschlag | Klicken, tippen oder Leertaste, dann nach vorn wischen |
| Topspin, Schmetterball | beim Treffen nach vorn wischen oder Leertaste |
| Unterschnitt | beim Treffen zurückziehen |
| Zielen | beim Treffen zur Seite wischen |
| Pause | Esc oder P |

## Umfang

- Drei Gegner: Anfänger, Verein, Profi
- Ein Satz, zwei Gewinnsätze oder endloses Training mit gespeichertem Rekord
- Ballphysik mit Luftwiderstand, Drall, Aufsprung und Netzkante
- Sätze bis 11 mit zwei Punkten Vorsprung, Aufschlagwechsel, Wiederholung bei Netzaufschlag

## Aufbau

Alles steckt in `index.html`: Physik, Gegner, Regeln, Ton, Oberfläche und 3D-Szene, jeweils mit einer Kommentarzeile überschrieben. Die Gegnerstärken stehen in der Tabelle `LV`.
