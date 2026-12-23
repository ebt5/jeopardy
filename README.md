# Jeopardy!

A host-run Jeopardy!-style game board for family game night. Built with Vite, React 19, and TypeScript. Everything runs in the browser — no backend, database, or server of your own.

**Live demo:** [https://ebt5.github.io/jeopardy/](https://ebt5.github.io/jeopardy/)

---

## Features

- **Game board** — 6 categories × 5 clues ($200–$1000). Click a cell to open the clue; Space reveals the response; `+` / `-` score the active clue value.
- **Daily Double** — Mark any clue in Setup. Daily Double cells look identical on the board until opened; then the host sets a wager.
- **Final Jeopardy** — Wagers, clue reveal, 60-second countdown, and TV-style lowest-score-first reveal. Includes original synthesized think music (Web Audio), or load your own local audio file (stored in IndexedDB on the host browser only).
- **Scoring** — Per-player scores on the host screen; phones stay in sync for Final Jeopardy.
- **Saved & preset boards** — Save / load / delete boards in `localStorage`, download or import JSON. Four built-in presets ship in the bundle (see [Preset boards](#adding-or-editing-preset-boards)).
- **AI clue generation** — Optional: paste your own xAI API key in Setup to generate a full board with Grok (`grok-3-mini`). Everything else works with no key.
- **Phone buzzers** — Players buzz from their phones over PeerJS / WebRTC. Host is the authority; no game server.

---

## Phone buzzers (PeerJS / WebRTC)

There is **no backend**. The host browser opens a PeerJS room; phones connect peer-to-peer (with public STUN, and short-lived TURN credentials when direct P2P fails). ICE / Peer config lives in [`src/buzzer/ice-config.ts`](src/buzzer/ice-config.ts).

### How players join

1. On the host, open **Phone Buzzer → Start Buzzer Room**.
2. The host shows a **room code** and a **QR code** linking to  
   `{origin}{pathname}#/buzz?room=CODE`  
   (see [`src/components/BuzzerHost.tsx`](src/components/BuzzerHost.tsx) and hash routing in [`src/main.tsx`](src/main.tsx)).
3. Players scan the QR or open the link, enter a name, and join. The host Peer ID is `jeopardy-buzz-{CODE}`.
4. Connected phones become game players (or reconnect via a stored device id). The host arms buzzers when a non–Daily Double clue opens; first valid buzz wins the round.

During Final Jeopardy, phones receive only their own wager/response state from the host — never other players’ secrets.

---

## Quick start

```bash
npm install
npm run dev          # Vite dev server (usually http://localhost:5173/jeopardy/)
npm run build        # tsc -b && vite build → dist/
npm run preview      # serve the production build locally
npm test             # unit tests (buzzer, sound, storage)
npm run test:e2e:music   # optional Playwright FJ music e2e
```

Node 22 is what the GitHub Pages workflow uses.

---

## Fork and deploy to GitHub Pages

1. Fork this repository on GitHub.
2. **Settings → Pages → Build and deployment → Source → GitHub Actions.**
3. Push to `main` (or run **Deploy to GitHub Pages** manually under Actions). The workflow is [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml): `npm ci` → `npm run build` → upload `dist` → deploy Pages.
4. **Base path:** `vite.config.ts` sets `base: '/jeopardy/'` to match this repo name.  
   **If your fork’s repo name is not `jeopardy`, change `base` to `'/<your-repo-name>/'`** (or `'/'` for a custom domain / user site). Otherwise assets 404.

No repository secrets are required for a plain deploy.

---

## AI clue generation

Optional, bring-your-own-key:

1. Create a key at [console.x.ai](https://console.x.ai) (set a spending limit).
2. In **Setup → AI Seed**, paste it into **xAI API key**.
3. Enter a prompt / category hints → **Generate game**.

The key is stored only in browser `localStorage` under `jeopardy_xai_api_key` ([`src/types.ts`](src/types.ts) / [`src/storage.ts`](src/storage.ts)) and is sent only to `https://api.x.ai` from the host browser ([`src/ai.ts`](src/ai.ts)). It is never written into saved boards, exported JSON, PeerJS messages, or the repo. Use **Forget key** on shared machines. **Never commit API keys.**

---

## Adding or editing preset boards

Presets are JSON files under [`src/boards/`](src/boards/), imported and registered in [`src/storage.ts`](src/storage.ts):

```ts
export const PRESET_BOARDS: (SavedBoard & { slug: string })[] = [
  { id: 'preset-family-thanksgiving-2026', slug: 'thanksgiving', ...(familyThanksgiving as Omit<SavedBoard, 'id'>) },
  { id: 'preset-reynolds-family-tg', slug: 'reynolds', ...(reynoldsFamilyTg as Omit<SavedBoard, 'id'>) },
  { id: 'preset-game-night-mix', slug: 'gamenight', ...(gameNightMix as Omit<SavedBoard, 'id'>) },
  { id: 'preset-christmas-2026', slug: 'christmas', ...(christmas2026 as Omit<SavedBoard, 'id'>) },
];
```

| Preset | URL |
|--------|-----|
| Family Thanksgiving 2026 | `?board=thanksgiving` |
| Reynolds Family TG | `?board=reynolds` |
| Game Night Mix | `?board=gamenight` |
| Christmas 2026 | `?board=christmas` |

`App` calls `presetConfigFromUrl` on load; after applying, the `?board=` query is cleared from the address bar.

### `savedAt` refresh

Built-in boards also land in `localStorage` (`jeopardy-saved-boards`). When the bundled preset’s `savedAt` is **newer** than the stored copy (same preset `id`), `refreshStalePresetBoards` replaces that snapshot. User-created boards (ids not in `PRESET_BOARDS`) are left alone. If the active game’s `boardName` matches a preset name, `refreshGameConfigFromPresets` overlays the latest clues on reload.

### Example board JSON (abbreviated)

```json
{
  "name": "My Custom Board",
  "savedAt": "2026-11-27T18:30:00-07:00",
  "categories": [
    {
      "name": "CATEGORY NAME",
      "clues": [
        {
          "value": 200,
          "answer": "Clue text shown first (the answer side)",
          "question": "What is the response?",
          "played": false,
          "dailyDouble": false
        }
      ]
    }
  ],
  "finalJeopardy": {
    "category": "FINAL CATEGORY",
    "answer": "Final clue text",
    "question": "What is the final response?"
  }
}
```

Use values `200, 400, 600, 800, 1000` (one each per category). Mark exactly one `dailyDouble: true` across the board if you want a Daily Double. Give the preset a stable `id` like `preset-my-board` and a unique `slug` when registering.

---

## Project structure

```
├── .github/workflows/deploy-pages.yml   # GitHub Pages deploy
├── index.html
├── vite.config.ts                       # base: '/jeopardy/'
├── package.json
├── src/
│   ├── main.tsx                         # Hash route: #/buzz?room=…
│   ├── App.tsx                          # Setup / play / Final Jeopardy
│   ├── types.ts                         # Clue, Player, SavedBoard, storage keys
│   ├── storage.ts                       # localStorage + PRESET_BOARDS + URL presets
│   ├── ai.ts                            # xAI board generation
│   ├── demo.ts                          # Blank / demo board helpers
│   ├── sound.ts                         # Synthesized SFX + FJ think music
│   ├── musicStorage.ts                  # Optional custom FJ audio (IndexedDB)
│   ├── boards/                          # Built-in preset JSON
│   ├── buzzer/                          # PeerJS host/phone, ICE, clock sync, FJ protocol
│   │   └── ice-config.ts                # STUN + TURN PeerJS config
│   └── components/                      # Board, Setup, ClueView, FinalJeopardy, buzzers…
└── tests/                               # Playwright-oriented e2e scripts
```

**Key files for common work**

| Change | Where |
|--------|--------|
| Preset board content | `src/boards/*.json` + `PRESET_BOARDS` in `storage.ts` |
| Vite / Pages path | `vite.config.ts` `base` |
| AI prompt / model | `src/ai.ts` |
| Think music | `src/sound.ts` (synth) / `src/musicStorage.ts` (custom file) |
| Buzzer join / ICE | `src/buzzer/useBuzzerHost.ts`, `useBuzzerPhone.ts`, `ice-config.ts` |
| Host UI | `src/components/Setup.tsx`, `Board.tsx`, `FinalJeopardy.tsx` |

---

## Notes for AI agents

- Read the source before changing behavior; this README tracks the code, not aspirations.
- Prefer small, focused diffs. Don’t rewrite Thanksgiving / Reynolds / Game Night Mix / Christmas 2026 boards unless asked.
- Preset updates: bump `savedAt` (ISO) when clue content changes so hosts refresh from the bundle.
- Unit tests: `npm test` (tsx scripts under `src/**/*.test.ts`). Run them before pushing.
- Optional e2e: `npm run test:e2e:music` and other scripts under `tests/` (need a local Chromium / Chrome).
- Do not add a login gate, hardcoded credentials, or commit API keys / `.env` secrets.
- Do not bundle the official Jeopardy! Think! theme (see below).
- `gh` may be available for read-only inspection; deploys happen via Actions on push to `main`.

---

## Music copyright note

This project ships **original synthesized** Final Jeopardy countdown music via the Web Audio API. Hosts may optionally load their **own** local audio file for personal use (it never leaves the browser).

**Do not bundle, commit, or redistribute the official Jeopardy! “Think!” theme** (or other copyrighted show audio). Keep custom uploads on the host machine only.
