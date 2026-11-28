# zachbienstock.com

The portfolio of a finance ops analyst who builds his own software: one site you can read in a minute, or walk through as a fox in a snowy 3D camp.

![The 3D basecamp: a low-poly fox in a snowy clearing, with landmarks for Projects, About, Experience, Life, Skills and Contact](public/work/basecamp.webp)

**Live:** [zachbienstock.com](https://zachbienstock.com)

## What it is

Two sites built on top of one content file:

- **Classic** (`/`, the home page): the operating statement. A fast, reading-first site whose hero checks every live project from your browser as the page loads.
- **3D basecamp** (pictured): a snowy scene where a fox walks you between landmarks. It opens in a window near the end of the classic page (an iframe, meaning a page inside a page, at `/?3d&embed`, loaded only when you walk in), or full page at `/?3d`.

Each mode ships as its own chunk (a separate download) with its own stylesheet, so they never share a document and the classic site stays fast.

## Why it's interesting

- **One source of truth.** Every fact on the site lives in `src/content/portfolio.js`. The classic site, the 3D camp and the AI assistant all read the same file, so nothing drifts out of sync.
- **Hand-built visual engines, no libraries.** A WebGL shader gradient, split-flap letter drums and a pencil-note generator, all in `src/classic/engines/`.
- **A live status board.** The hero pings each project straight from the visitor's browser and times the answer, so "it's live" is shown, not claimed.
- **An AI assistant with guard rails.** Its answers are built from that same content file, and both serverless functions are rate-limited per visitor, with 22 tests covering the limits and input caps.
- **Demo clips recorded by a robot.** One click on a GitHub Action opens each project's live site in a headless browser (a browser with no screen) and records fresh clips for the Work section.

**Stack:** React 19, TypeScript, Tailwind v4, Motion, React Three Fiber and three.js (with cannon-es physics) for the 3D camp, Vite, and Vercel serverless functions.

## Run it

```bash
npm install
npm run dev        # http://localhost:5173
npm run typecheck  # the classic site is TypeScript
npm run lint
npm test           # the api's rate limits and input caps (no keys needed)
npm run build
```

`api/` holds two Vercel functions: `chat` (the AI assistant, context built from `src/content/portfolio.js`) and `contact` (email + SMS). They need `OPENAI_API_KEY`, `RESEND_API_KEY` and the Twilio variables in `.env.example`; under `vite dev` they 404 and the UI says so.

Both are rate-limited per visitor IP: chat allows 10 questions a minute and 60 a day, contact 3 messages per 10 minutes and 10 a day. Past that they answer 429 and the chat panel suggests email instead; oversized or malformed input gets a 400. The counts live in each function instance's memory, so they slow a script down rather than stop a determined one. `api/_lib/guard.js` explains what would make them hard limits.

## Where things live

| Path | What |
|---|---|
| `src/content/portfolio.js` | Every fact on the site: profile, roles, projects, photos. Both modes and the AI read it. |
| `src/classic/` | The classic site (React 19, TypeScript, Tailwind v4, Motion). |
| `src/classic/engines/` | Dependency-free engines from [Atelier](https://github.com/ZbienVC/atelier)'s motion lab: the WebGL shader gradient, split-flap drums, and the pencil-annotation generator. |
| `src/classic/lib/pings.ts` | The status board: `HEAD` requests in `no-cors` mode, timed in the browser. |
| `src/hub/`, `src/journey/` | The 3D mode (React Three Fiber). |
| `public/work/` | Screenshots of the live sites (cover, full page, phone). |
| `DESIGN.md` | Both identities: palette, type, signatures, what each one refuses. |

## Little things worth knowing

- Press <kbd>W</kbd> (or open `/?work`) for **Show the work**: pencil notes across the page explaining how each piece is built.
- <kbd>⌘</kbd>/<kbd>Ctrl</kbd>+<kbd>K</kbd> or <kbd>/</kbd> opens the palette. Anything it can't find, it offers to ask the AI.
- Project sheets are linkable: `/#work/fieldsense`.

---

Built by Zach Bienstock · [zachbienstock.com](https://zachbienstock.com)
