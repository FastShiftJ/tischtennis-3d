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

Die Ballspur zeigt den Spin: orange für viel Topspin oder Kurve, blau für Unterschnitt. Blaue Bälle nicht nur blocken, sonst landen sie im Netz.

## Umfang

- **Turnier:** sechs Gegner mit eigenem Stil und eigenen Schwächen, von Lotte bis Soraya
- **Freies Spiel:** Anfänger, Verein und Profi, ein Satz oder zwei Gewinnsätze
- **Training** mit gespeichertem Rekord
- **Orte:** Turnhalle, Park und Dachterrasse
- **Schläger:** sechs Modelle mit Tempo, Spin und Kontrolle, fünf davon zum Freischalten
- **Erfolge und Tagesaufgabe**, Zeitlupe nach tollen Ballwechseln
- Ballphysik mit Luftwiderstand, Drall, Aufsprung und Netzkante

## Aufbau

Alles steckt in `index.html`, jeder Abschnitt hat eine Kommentarzeile. Zum Anpassen: `LV` (freie Gegner), `TOUR` (Turnier), `BATS` (Schläger), `ACH` (Erfolge), `TASKS` (Tagesaufgaben), `BUILD` (Orte).

Der Spielstand liegt im `localStorage` unter `tt-save`. Die älteren Schlüssel `tt-record`, `tt-set` und `tt-mute` gelten weiter.
