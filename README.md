# Muse Chess ♞

A mini chess website — play online with a friend from anywhere, play against
the engine, or play two-player on one device. Free, no account, no backend,
no build step. Just static files, made to host on **GitHub Pages** (free tier).

Built for Mohamed. Muse is his Jarvis; this is Muse's board.

## Features

- **Play a Friend online** — create a game, get a 6-character room code and a
  shareable link (`?room=CODE`). Your friend opens the link (auto-joins) or
  enters the code. Moves, chat, resign, draw offers and rematches (colours
  swap) sync in real time, browser-to-browser over WebRTC.
- **Play vs Engine** — five levels from Beginner (~600) to Master (2200+),
  play as White, Black or Random.
- **Local 2-player** — same device, pass and play, with a Flip button.
- **Clocks** — none, 1, 3, 5 or 10 minutes, plus optional increment
  (0/1/2/5 seconds). In friend games the host's clock is the referee.
- Legal-move highlights, last-move and check highlighting, coordinates,
  captured pieces + material difference, move list in algebraic notation,
  promotion picker, undo (engine/local), resign, draw offers, sounds,
  mobile-first board that fills the screen with big tap targets, proper
  cburnett SVG pieces (also in captured-piece rows and the promotion picker).

## How to play with a friend

1. Open the site, tap **Play a Friend**.
2. Pick your colour (White / Black / Random) and the clock, then tap
   **Create game**.
3. Send your friend the **link** (Copy link button) or the **6-character code**.
4. Your friend opens the link — they join automatically — or opens the site,
   taps **Play a Friend**, enters the code and taps **Join game**.
5. White moves first. Keep the tab open while you play; if the connection
   drops, the board is kept and either player can tap **Reconnect** with the
   same code, and the position re-syncs from the host.

Notes: there is no account and no game server. The two browsers connect
directly (WebRTC data channel), using PeerJS's free cloud service only to
introduce them to each other (signalling). A small number of strict networks
(some symmetric NATs) can block direct WebRTC connections; trying a different
network (e.g. mobile data vs Wi-Fi) usually fixes it.

## Engine

The site first tries to load **Stockfish 10** — the open-source Stockfish
engine compiled to JavaScript
([stockfish.js](https://github.com/niklasf/stockfish.js), GPL-3.0) — from the
cdnjs CDN, running in a Web Worker and spoken to over the UCI protocol.
Difficulty levels set Stockfish's *Skill Level* option plus search depth/time.

If Stockfish can't load (CDN blocked, very old browser, timeout), the site
falls back to a small **built-in engine written in this page**: alpha-beta
search with piece-square tables and capture move-ordering, with deliberate
near-best/blunder sampling at low levels so beginners can win. The page header
always says which engine is actually playing — it never claims Stockfish when
the fallback is in use.

Chess rules (legal moves, check/checkmate/stalemate/draw detection, SAN, FEN,
promotion) come from [chess.js](https://github.com/jhlywa/chess.js) 1.4.0
(BSD-2-Clause), loaded as an ES module from jsDelivr.
Online play uses [PeerJS](https://peerjs.com) 1.5.5 (MIT) from jsDelivr.
Pieces are the **cburnett** set by Colin M.L. Burnett — the classic flat
Staunton-style set used by Lichess and Wikipedia — embedded inline as SVG in
`index.html` (all 12 pieces, ~8 KB total), so there are no external piece
images to break or hotlink. The cburnett artwork is multi-licensed by its
author (GPLv2+, BSD and GFDL); this site uses it with attribution, sourced
from [lichess-org/lila](https://github.com/lichess-org/lila/tree/master/public/piece/cburnett)
(`public/piece/cburnett/`). The board is sized to fill the phone screen
(full viewport width on mobile, most of the viewport height on desktop),
with player bars/clocks compact above and below it.
Not affiliated with Chess.com or Lichess; no Chess.com branding or
proprietary piece assets are used — the look is inspired by classic
green-and-cream boards, the artwork is cburnett.

## Deploy on GitHub Pages (free)

1. Create a new GitHub repository (e.g. `muse-chess`) — public is fine;
   there are no secrets or API keys in this site.
2. Upload `index.html` and `README.md` to the repository root
   (GitHub web UI: **Add file → Upload files**, or `git push`).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source: Deploy from a branch**,
   **Branch: `main`**, folder **`/ (root)`**, then **Save**.
5. Wait a minute, refresh the Pages settings page, and GitHub shows your URL:
   `https://<your-username>.github.io/muse-chess/`
6. Open that URL on your phone, create a game, and send the link to a friend.
   Tip: **Add to Home Screen** in your phone browser for an app-like icon.

Every future change is just: edit `index.html`, push/upload, Pages redeploys
automatically.

## Run locally

Any static file server works (ES modules + WebRTC need `http(s)://`, not
`file://`, for full behaviour):

```bash
cd mini-chess-site
python3 -m http.server 8000
# open http://localhost:8000
```

Friend games also work from localhost for testing: open the site in two
browser windows/tabs, create a game in one, join with the code in the other.

## Files

- `index.html` — the whole site (HTML + CSS + JS, no build step).
- `README.md` — this file.

## Limitations

- Friend games are peer-to-peer: both players must keep the page open, and
  there is no matchmaking, ratings, accounts or saved game history.
- Clocks are friendly-game accurate, not tournament-grade; the host is referee.
- Stockfish loads from a CDN (~1.4 MB) on first engine use; the built-in
  fallback covers failures.
