# NOX GAMES website

The official site of NOX GAMES, live at **https://nihalanas79-web.github.io/nox-games/**

- `index.html` is the website.
- `trailer.mp4` is the Project Psyche trailer.
- `game/` is the playable web build of Project Psyche (exported from Godot 4.8, Web preset).
- `img/` holds the screenshots, logo and cover pictures.
- `games.json` lists extra games for the "NOX library" section.

## Add a game to the library

1. Upload a 16:9 cover picture into the `img` folder (for example `img/my-game.jpg`).
2. Open `games.json`, press the pencil to edit, and add an entry:

```json
[
  {
    "title": "My Next Game",
    "genre": "Horror",
    "status": "Coming soon",
    "desc": "One or two sentences about the game.",
    "link": "https://nihalanas79-web.itch.io/my-next-game",
    "cover": "img/my-game.jpg"
  }
]
```

Separate several games with commas. `link` must start with `https://` and can be left out.
3. Commit. The site updates in about a minute.

## Update Project Psyche

Export the Web preset from Godot, then replace the files in `game/` with the new
`index.html`, `index.js`, `index.wasm`, `index.pck` and the other exported files.
