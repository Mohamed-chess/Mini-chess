# Muse Chess ♞

A free educational chess website and student computer science project —
learn how the pieces move, opening principles, tactics and endgames, play
online with a friend from anywhere, play against the engine, or play
two-player on one device, then analyse the game with Stockfish. Free, no
account, no backend, no build step. Just static files, made to host on
**GitHub Pages** (free tier).

Built by Mohamed. Muse is his Jarvis; this is Muse's board.

## Features

- **Play a Friend online** — create a game, get a 6-character room code and a
  shareable link (`?room=CODE`). Your friend opens the link (auto-joins) or
  enters the code. Moves, chat, resign, draw offers and rematches (colours
  swap) sync in real time through a free realtime relay (Metered) over a
  secure WebSocket, so it works on school Wi-Fi and mobile data. Both
  players see the same interface/theme; each sees their own pieces at the
  bottom. No names are asked for or stored — the room creator shows as
  **Host** and the joiner as **Guest** in the player bars, chat, waiting
  messages and results.
- **Play vs Engine** — five levels from Beginner (~600) to Master (2200+),
  play as White, Black or Random.
- **Local 2-player** — same device, pass and play, with a Flip button.
- **Friend Bots** — Reverse Ethan, Sayed, Pratik, Mohamed, Gurbir, Craig and Ethan, built from every
  public Chess.com game on their accounts pooled: opening book from
  actual move frequencies, style biases (capture/check hunger, early queen,
  castling tendency), human think-times sampled from their real game clocks,
  and move quality sampled at rating-calibrated rates (best/good/inaccuracy/
  mistake/blunder bands vs Stockfish MultiPV, with a human-like mistake
  model: plausible errors only — no free queen/rook gifts or mate-in-1
  handouts; purposeful play weighted by each person's pooled style —
  development, castling/defence, punishing hanging pieces, endgame
  conversion, avoiding repetition when winning) so they play like their set
  Muse rating — Reverse Ethan 9999, Mohamed 650, Pratik 700, Sayed 630, Gurbir 600, Craig 490, Ethan 1 (ratings set by Mohamed; Reverse Ethan is Ethan inverted — d4 not e4, e5 vs e4 not Nf6, castles early, queen stays home, fast confident timing, inverted-colour black-king avatar — and plays best moves only: 100% best-band calibration, 0cp error cap, deeper Stockfish search, anti-Ethan style weights only break near-best ties; Ethan, formerly Butt @b-u-t-t, all-games performance 562 + 10% was 618 from 21 games, set to 1 Elo by Mohamed with the same style/book/timing; Craig's calculated performance + 10% was 287). See `bots-analysis.md`.
- **Custom games** — board editor with piece palette (place/remove/erase),
  fun presets (5 Queens vs normal, Queen army, Knight army, Pawns only,
  Kings only), side to move, castling rights, en passant, FEN import/export
  and share links (`?fen=...`). Play the position vs Engine, a Friend Bot,
  Local 2P, or a Friend online (host sends the start FEN, guest loads it).
  Silly material is allowed; structural illegality (missing/extra kings,
  pawns on rank 1/8, adjacent kings, side-not-to-move in check, impossible
  castling/en-passant) is blocked with friendly errors.
- **Puzzles** — 93 tactics puzzles sampled from the Lichess puzzle database
  (CC0), popularity-filtered across rating bands (697–2055) and themes
  (mate in 2/3, fork, pin, skewer, discovered attack, deflection, trapped
  piece, hanging piece, endgame, sacrifice). Every solution verified legal
  with chess.js; mate puzzles verified to end in checkmate. Theme/difficulty
  filters, hint, show solution, wrong-move feedback, and a localStorage
  puzzle rating (Elo vs puzzle rating) with streak.
- **Clocks** — none, 1, 3, 5 or 10 minutes, plus optional increment
  (0/1/2/5 seconds). In friend games the host's clock is the referee and
  re-syncs the guest every few seconds (and after every move), so both
  screens show the same clocks.
- **Free Game Review / analysis** — see below. No account, no paywall.
- **Premoves & undo** — queue one premove while your opponent thinks in
  online friend games and vs Friend Bots (highlighted, executes instantly if
  still legal, cancels cleanly if not; right-click or tap elsewhere to
  cancel). Undo works everywhere: online it sends your opponent an
  accept/decline request, vs bots/engine it takes back the full round, and
  locally it steps back one ply at a time.
- **Drag and drop** — hold a piece and move it (mouse or touch); it lifts and
  follows your cursor with legal targets highlighted, drops on a legal square
  to move, snaps back otherwise. Click-to-move still works too. Dragging is
  transform-only (`translate3d` in `requestAnimationFrame`, cached board rect,
  no drop-shadow filters, no board re-render on pickup) so it stays smooth.
  Rendering is incremental overall: the 64 squares are built once and only
  changed squares repaint, panels/move-list repaint only when their inputs
  change, and the 100 ms clock tick updates only the two clock labels.
- **Full draw/end rules** — see "Draw and end-of-game rules" below.
- Legal-move highlights, last-move and check highlighting, coordinates,
  captured pieces + material difference, move list in algebraic notation,
  promotion picker, undo (engine/local), resign, draw offers, sounds,
  proper cburnett SVG pieces (also in captured-piece rows and the promotion
  picker).
- **Desktop-first layout** (Mohamed plays on desktop): big board taking most
  of the viewport height, vertical evaluation bar beside it, and a dark
  right-hand sidebar with **Play / Moves / Analysis / Chat / Learn / Minecraft**
  tabs, in the
  style of classic chess sites. Still usable on mobile, where it stacks.


## Learn tab (educational section)

The **Learn** tab is a genuine set of chess lessons written for this
project, in collapsible sections so it never overwhelms the Play view:

1. **How to play** — board setup, algebraic notation, how each piece moves
   and captures (with cburnett SVG piece icons and approximate values),
   check/checkmate/stalemate, castling, en passant, promotion, and the
   draw rules implemented on the site (threefold/fivefold repetition,
   fifty/75-move rules, insufficient material, stalemate, timeout vs
   insufficient mating material).
2. **Opening principles & common openings** — centre control, development,
   castling, queen safety and rook connection, plus the Italian Game
   (C50), Ruy Lopez (C60), Sicilian Najdorf (B90), Caro-Kann (B12),
   Queen's Gambit (D06) and London System (D02) with ECO codes and the
   ideas behind each.
3. **Middlegame tactics** — fork, pin, skewer, discovered attack and
   back-rank mate, each with a puzzle position and a hidden solution.
4. **Endgame basics** — king-and-queen mate (including stalemate traps),
   opposition, and practical endgame habits.
5. **How Stockfish analysis works** — what Stockfish/NNUE is, evaluation in
   centipawns, win %, what Brilliant/Great/Best/Excellent/Good/Book/
   Inaccuracy/Mistake/Miss/Blunder mean, what accuracy % does and does not
   tell you, and a step-by-step method for improving with Game Review.
   Links to stockfishchess.org and Lichess Learn/Practice.
6. **About this CS project** — a write-up suitable to show a computer
   science teacher: HTML/CSS/JavaScript interface and incremental board
   rendering, chess.js rules, Stockfish 19 Lite WebAssembly analysis
   (parallel workers), PeerJS/WebRTC friend games with host validation,
   and GitHub Pages static hosting, with open-source licence credits
   (Stockfish GPL-3.0, chess.js BSD-2-Clause, cburnett pieces
   GPLv2+/BSD/GFDL, PeerJS MIT).

Most lessons have a **Try on board** button. Examples load into Local 2P
practice (openings load with their move history, so the Moves tab and
opening name work; tactic/endgame examples load from FEN). Loading an
example never silently destroys a live game: if a game is in progress the
site asks for confirmation first, and confirming during a friend game
leaves that game and switches to Local 2P. The page title and meta
description describe the educational purpose accurately:
"Muse Chess — Learn Chess, Play Friends & Analyse Games with Stockfish".

## Minecraft Education link

The **Minecraft** tab is a clearly labelled educational link panel. It does
not embed or run Minecraft Education inside Muse Chess. Its buttons open the
official Minecraft Education website (https://education.minecraft.net/) in a
new tab for download and sign-in information. Minecraft Education requires
its own app and normally a school Microsoft account/licence; Muse Chess does
not collect Microsoft credentials. The link is not loaded until clicked, so
the chess site's school-proof initial load is unchanged.

## Game Review & analysis (free, open source)

Hit **Review game** any time (or on the game-over screen). Stockfish analyses
every position in your browser **in parallel**: a small pool of Stockfish 19
Lite workers (2 on touch/weak devices such as school iPads, 3 on desktop,
reusing the main engine worker) shares the positions at one **fixed depth
per device (11 weak/touch, 13 desktop), never time-based**, so re-running a
review on the same device gives identical classifications and accuracy.
Review opens with visible progress immediately; if Stockfish is blocked by
the network it times out within ~6s total and the built-in engine (fast
internal move generation, exact best/second-best) analyses instead, and a
hung engine worker is abandoned after a few seconds rather than freezing
the review. Evals are cached by position + engine + exact depth — in memory and
in `localStorage`, so re-reviewing a game (even after reloading the page) is
instant and identical, and repeated positions are analysed only once.
Positions are also pre-analysed in the background during bot/local/engine
games, and for online friend games analysis starts the moment the game ends
(never during live play — fair play), so review is fast there too.
Classifications are computed once from those stored evals, and the board badge, move list,
summary counts and accuracy all read that single result — they cannot
disagree. Terminal positions need no engine time. The board follows
the analysis position-by-position, and when the
review finishes the board **plays through the game automatically** — Play/Pause
button, Slow/Normal/Fast speed, classification badge on the moved piece,
best-move arrow, eval bar, move-list highlight with auto-scroll, eval-graph
cursor and per-move explanation all move in sync. Clicking a move, the graph,
nav buttons or arrow keys pauses playback and jumps there. If Stockfish can't
load, the built-in engine analyses instead and the panel says so — it never
claims Stockfish when the fallback is in use.

You get, chess.com-Game-Review-style (inspired-by design; no Chess.com
assets, logos or text):

- **Centred comparison table**: both players' names and **Accuracy %** at the
  top centre, then one row per classification — White count and bar |
  icon + label centred | Black bar and count — with the better side
  highlighted (more is better for Brilliant/Great/Best/…; fewer is better
  for Inaccuracy/Mistake/Miss/Blunder) and a one-line accuracy verdict, so
  the difference between the two players reads at a glance.
- **Move classifications** with icons in the move list: Brilliant (!!),
  Great (!), Best, Excellent, Good, Book, Inaccuracy (?!), Mistake (?),
  Miss, Blunder (??).
- **Evaluation graph** over the game — click it (or any move) to jump to that
  position; first/prev/next/last buttons and ←/→/Home/End keys step through.
- **Best-move arrow** on the board, an explanation per move ("Blunder — Nf3
  was best"), the engine's principal variation in SAN, and opening-name
  detection from a small built-in ECO table (common lines; early theory moves
  are classified Book).
- **Live analysis toggle**: evaluation bar, best-move arrow and top line
  during engine/local games. It is disabled during a live friend game until
  the game ends (fair play), and Review always works on a snapshot, so it can
  never disturb — or leak to — a live game.
- **Interactive exploration**: in review, play a different move on the board
  at any position to start a variation — no cap on depth (50+ moves fine).
  Play both sides yourself or tap **Engine reply**; every explored move is
  analysed (same fixed per-device depth, serial queue, position-keyed eval cache) and gets the
  same classification icon/badge, explanation, eval and best-move arrow as
  game moves. Back/Forward (or ←/→) step through the variation, the
  variation move list is clickable, branching truncates the old future, and
  **Return to main line** restores the reviewed game exactly — the original
  game, review results and any live game are never altered.
- **Copy PGN / Copy FEN** from the Analysis tab (FEN follows the explored
  position while exploring).

How the numbers work (also documented in `index.html`):

- Evaluation is converted to win probability with a Lichess-style logistic
  curve: `win% = 50 + 50 * (2 / (1 + exp(-0.00368208 * cp)) - 1)`.
- A move is classified by win% lost versus the engine's best move:
  Excellent ≤3, Good ≤6, Inaccuracy ≤11, Mistake ≤20, Blunder >20.
  Best = the engine's top move (or ≤1 win% / ≤10 cp lost). Great = best move
  when every alternative is ≥12 win% worse (MultiPV 2). Brilliant = a
  best/near-best sacrifice of ≥2 points of material that keeps a healthy
  position. Miss = a clearly winning position (≥80%) let slip to ≤65%
  without becoming lost. Book = in the built-in opening table.
- Per-move accuracy uses the Lichess formula
  `103.1668 * exp(-0.04354 * win% lost) - 3.1669`, clamped to 0–100 and
  averaged per player (Book moves count as 100).

## Draw and end-of-game rules

Implemented in all modes (engine, friend, local), following FIDE rules:

- **Threefold repetition — claimable.** When the same position (pieces, side
  to move, castling rights, and en passant only if a capture is really
  possible) occurs for the third time, the player to move gets a
  **Claim draw** banner. The game continues if they move instead.
- **Fivefold repetition — automatic draw**, no claim needed.
- **Fifty-move rule — claimable** at 100 halfmoves with no pawn move or
  capture; **75-move rule (150 halfmoves) — automatic draw**. Checkmate on
  the move that reaches fivefold/75 still wins.
- **Stalemate, insufficient material** (king vs king, king + minor vs king,
  same-colour bishops) — automatic draw.
- **Timeout vs insufficient mating material**: if you flag but your opponent
  has only a king, king + one minor, or same-colour bishops only, it is a
  draw, not a loss.
- **Resignation and agreed draws** (draw offers in friend/engine/local).
- In friend games a guest's draw claim is validated by the host (referee)
  against the authoritative position/history before both screens end, so
  they always agree; automatic results sync from the host too. The engine
  claims a claimable draw when it is not clearly winning, and a valid human
  claim against the engine always succeeds.
- The result, result code (`1-0` / `0-1` / `1/2-1/2`) and reason are shown
  on the result screen, in the Game Review summary, and in copied PGN
  headers (`Result` / `Termination`).

Note: chess.js `isDraw()` lumps threefold + fifty-move + insufficient
material together, so the site counts position repetitions and the halfmove
clock itself to distinguish claimable from automatic draws.

## How to play with a friend

1. Open the site and tap **Play a Friend**. No name needed — you will show as **Host**, your friend as **Guest**.
2. Pick your colour (White / Black / Random) and the clock, then tap
   **Create game**.
3. Send your friend the **link** (Copy link button) or the **6-character code**.
4. Your friend opens the link — they join automatically — or opens the site,
   taps **Play a Friend**, enters the code and taps **Join game**.
5. White moves first. Keep the tab open while you play; if the connection
   drops, the board is kept and either player can tap **Reconnect** with the
   same code, and the position re-syncs from the host.

Notes: there is no account. Moves travel through Metered's free realtime
relay over a secure WebSocket (port 443), so strict school networks and
mobile data work — no direct browser-to-browser connection is needed.

## Engine

Stockfish is the best open-source chess engine (GPLv3, top of CCRL/TCEC,
powers Lichess and Chess.com analysis), so that is what analyses your games.
The site first loads **Stockfish 19 Lite** — Stockfish 19 compiled to
single-threaded WebAssembly by Nathan Rugg
([nmrugg/stockfish.js](https://github.com/nmrugg/stockfish.js), GPL-3.0;
npm package `stockfish@19.0.2`, files
`bin/stockfish-19-lite-single.js` + `.wasm`, ~1.85 MB with the NNUE net
embedded) from the unpkg CDN. Single-threaded means it needs no
COOP/COEP headers and no SharedArrayBuffer, so it works on GitHub Pages;
the full Stockfish 19 net is ~99 MB, far too heavy to download per visit,
so Lite is the right browser build — still vastly stronger than the old
pre-NNUE Stockfish 10. It runs in a Web Worker (Blob wrapper, wasm URL in
the worker hash) over UCI; difficulty levels set *Skill Level* + depth/time.
Fallback chain: Stockfish 19 Lite → Stockfish 10 asm.js (cdnjs) → built-in
engine, and the header pill always names the engine actually running.

If Stockfish can't load (CDN blocked, very old browser, timeout), the site
falls back to a small **built-in engine written in this page**: alpha-beta
search with piece-square tables and capture move-ordering, with deliberate
near-best/blunder sampling at low levels so beginners can win. The page header
always says which engine is actually playing — it never claims Stockfish when
the fallback is in use.

Chess rules (legal moves, check/checkmate/stalemate/draw detection, SAN, FEN,
promotion) come from [chess.js](https://github.com/jhlywa/chess.js) 1.4.0
(BSD-2-Clause), **bundled inline in `index.html`** (not loaded from a CDN), so
the board, buttons and Learn tab still work on networks that block CDNs.
Online play uses [PeerJS](https://peerjs.com) 1.5.5 (MIT), also **bundled
inline**; friend mode still needs PeerJS cloud signalling and WebRTC to be
reachable on the network. Stockfish remains an optional CDN load with the
built-in engine as fallback.
Pieces are the **cburnett** set by Colin M.L. Burnett — the classic flat
Staunton-style set used by Lichess and Wikipedia — embedded inline as SVG in
`index.html` (all 12 pieces, ~8 KB total), so there are no external piece
images to break or hotlink. The cburnett artwork is multi-licensed by its
author (GPLv2+, BSD and GFDL); this site uses it with attribution, sourced
from [lichess-org/lila](https://github.com/lichess-org/lila/tree/master/public/piece/cburnett)
(`public/piece/cburnett/`). The layout is desktop-first: a large board
(most of the viewport height) with a vertical eval bar and a dark sidebar
(Play / Moves / Analysis / Chat); on mobile it stacks with the board near
full width.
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
6. Open that URL on your desktop (or phone), create a game, and send the link
   to a friend.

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
- Stockfish 19 Lite loads from a CDN (~1.85 MB wasm) on first engine use; the built-in
  fallback covers failures. Game Review spawns up to 4 extra Stockfish
  workers on first use (browser-cached wasm, 16 MB hash each), so the first
  review includes worker start-up; later reviews reuse the pool and the
  per-position cache. Very long games still take proportionally longer,
  with progress, ETA and Cancel.
- Opening detection covers common lines only (small built-in table), and
  Brilliant/Great detection is a documented heuristic, not Chess.com's
  proprietary algorithm — classifications will differ in edge cases.
