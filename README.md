# Learning Chess Cat 🐱♟

A single-file, fully offline chess-opening explorer for 800–1200 rated players.
Click through each move, watch the arrows and colored squares on the board, and let
**Coach Cat** explain the idea behind every move.

**Open `learning-chess-cat.html` in Chrome or Edge – that's it.** No internet, no build step.

## What's inside

- **30 lessons, 90 lines, 1,816 explained moves**
  - Play as White: Italian (Giuoco Piano, Two Knights), Ruy Lopez, Scotch, Vienna, London System, Queen's Gambit, English, Four Knights (Scotch), Evans Gambit, King's Gambit
  - Black vs 1.e4: Sicilian Accelerated Dragon, Caro-Kann, French, Scandinavian, Petrov, Pirc
  - Black vs 1.d4: Queen's Gambit Declined, Slav, King's Indian, Nimzo-Indian, Dutch (Stonewall)
  - Opening traps: Legal's Mate, Fried Liver, Fishing Pole, Noah's Ark, Lasker Trap, Englund Gambit Trap, Elephant Trap, Stopping Scholar's Mate
- Branches for common replies and common mistakes, plus a "Plan after the opening" at the end of every line
- Hand-written chess rules (castling, en passant, promotion, legal-move checks), hand-drawn SVG pieces, Web Audio sounds
- Keyboard: `→` / `←` step, `Home` / `End` jump, `F` flips the board
- **Off-book help**: when the opponent leaves the lesson, Coach Cat names their threat, your best answer and why,
  and suggests switching lines or lessons if the position gets tough
- **Keep playing** after the book line ends: click a piece, then a square, and Coach Cat follows along
- **Evaluation bar**, **top-3 engine lines** and **move ratings** (📖 Book, ★ Best, ✓ Good, ?! Inaccuracy, ? Mistake, ?? Blunder)
  from **Stockfish 19 (lite)**, embedded in the page as base64 WebAssembly and run in a Web Worker (depth 18, max 1.2 s per position).
  Ratings use lost winning chances, like lichess. If the worker cannot start, a small built-in engine takes over.
- **Game review**: paste the PGN of a game you played. Stockfish rates every move, gives both sides an accuracy score
  (lichess-style formula), draws an evaluation graph, lists your key mistakes with the better move, and tells you
  which lesson your opening belongs to and how long the game followed it
- "Mark as learned" ✓ saved in `localStorage`

On load the page **replays every move of every line** with its own rules engine. Any illegal move,
bad arrow code or missing explanation is printed to the console and shown in a red box on the page.

## Adding a new opening

All lessons live in the `OPENINGS` array inside `<script id="data">`. Add one object:

```js
{
  id: 'petrov',                 // unique id (used for the ✓ in localStorage)
  group: 'e4',                  // 'white' | 'e4' | 'd4' | 'trap'  → sidebar section
  side: 'b',                    // 'b' auto-flips the board to Black's side
  name: 'Petrov Defense', eco: 'C42',
  intro: '<b>Who is it for:</b> ... <b>Main idea:</b> ...',
  main: {
    moves: [
      // [SAN, explanation, marks]
      ['e4',  'White takes the center.', 'e2e4'],
      ['e5',  'Black mirrors.', 'e7e5'],
      ['Nf3', 'Attack e5.', 'g1f3 o:f3e5'],
      ['Nf6', 'Counterattack e4 instead of defending.', 'g8f6 r:f6e4 e4']
    ],
    plan: ['Bullet 1', 'Bullet 2', 'Bullet 3']
  },
  branches: [
    {
      label: 'If White plays 3.Nxe5', // button text
      at: 4,                          // main-line half-moves played before the branch starts
      moves: [['Nxe5', '...', 'f3e5'], ['d6', '...', 'd7d6 o:d6e5']],
      plan: ['...']
    }
  ]
}
```

- **SAN**: standard notation (`Nf3`, `O-O`, `exd5`, `e8=Q`). Add `?`, `??`, `!`, `?!` to show a
  verdict – Coach Cat looks shocked on `?` and starry-eyed on `!` and checkmates.
- **marks** (space-separated): `e2e4` = arrow, `d5` = highlighted square. Prefix a color:
  `g:` green (default), `o:` orange, `r:` red, `b:` blue – e.g. `r:c4f7 o:f7`.
- **tips** (optional): `tips: [{ moves: 'e4 e5 Nf3 Nc6 Bb5 Nf6', text: 'Advice…', lesson: 'other-id' }]` – when a game
  reaches those moves (e.g. the opponent leaves the lesson), Coach Cat shows the advice and an "Open lesson" button.
- **at**: e.g. `at: 6` means the branch replaces White's 4th move (after 1.e4 e5 2.Nf3 Nc6 3.Bb5 a6).

Then reload the page: the self-test reports `✅ Self-test OK` in the console, or tells you exactly
which move is wrong.

## Third-party code

The page embeds **Stockfish 19** ([official-stockfish/Stockfish](https://github.com/official-stockfish/Stockfish)) in the
WebAssembly build from [stockfish.js v19.0.1](https://github.com/nmrugg/stockfish.js) by Nathan Rugg (`stockfish-19-lite-single`).
Stockfish is free software under the **GNU GPL v3**, see `LICENSE-stockfish.txt`; its source code is available at the links above.
