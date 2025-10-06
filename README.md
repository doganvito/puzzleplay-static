# PuzzlePlay (Static)
Statische, client-side Jigsaw-Puzzle-Version vorbereitet für GitHub Pages.

## Funktionen
- Klassisches Jigsaw Puzzle (Grid-basiert)
- Unterstützt bis zu 1000 Teile (rows*cols <= 1000)
- Bild per Upload oder Bild-URL
- Teile ziehen & in Kästchen platzieren
- Level lokal speichern (localStorage)
- **Share-Link**: aktueller Puzzle-Zustand wird in die URL (Fragment) als Base64-JSON kodiert — so kann jeder denselben Zustand laden (nicht echtzeit-synchronisiert).

## Limitierungen & Hinweise
- Diese Version ist rein client-side. Echte Live-Multiplayer (Echtzeit) erfordern ein kleines Backend / Signalisierungsserver (z. B. WebSocket, PeerJS Signalserver).
- Sharing benutzt die URL-Fragment (`#state=...`). Manche Browser haben Beschränkungen bei sehr großen Zuständen.
- Für sehr große Bilder oder viele Teile kann das Browserspeicherverhalten variieren.

## Deployment
1. Entpacke die ZIP und lade den Ordner `puzzleplay_static` in ein neues GitHub-Repository.
2. Aktiviere GitHub Pages (Settings → Pages → branch `main` / root).
3. Öffne die Seite: `https://<dein-github-name>.github.io/puzzleplay_static/`

