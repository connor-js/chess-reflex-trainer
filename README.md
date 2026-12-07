# Chess Reflex Trainer

**▶ Live demo: [https://connor-js.github.io/chess-reflex-trainer/](https://connor-js.github.io/chess-reflex-trainer/)** (runs in your browser, nothing to install)

A self-contained chess training app in **one HTML file**. Open it in a browser; there is no install, no server and no account.

*Built November 2026 (personal project).*

## Features
- **Rated puzzles by theme:** real game positions from the [Lichess puzzle database](https://database.lichess.org/#puzzles) (CC0). Each theme has its own rating, which rises when you solve cleanly and falls when you miss, and new puzzles are picked around your current level.
- **23 drills** for tactics, habits, board vision, fundamentals and endgames, including rook-ending technique and tablebase-checked endgame drills.
- **Look-ahead levels:** set how many moves deep the drills make you calculate.
- **Reflex timer** (5–60 s): a rated puzzle only counts if it's solved in time.
- **Training plan and progress view**, saved in the browser (`localStorage`), with export and import to move progress between devices.
- **Full board UI:** drag and drop or click to move, sliding animations, move sounds, coordinates, flip.
- **Keyboard shortcuts:** `Enter` check/next · `H` hint · `S` solution · `F` flip · `T` themes

## How it works
Everything is plain JavaScript in `index.html`: its own move generator, FEN/SAN handling, a small tactical search,
position generators for the drills, and the embedded puzzle set.

## Run it
Open `index.html`, or try it live with GitHub Pages (Settings → Pages → deploy from `main`).
