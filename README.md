<p align="center"><img src=".github/readme/banner.png" alt="Zach Bienstock: the portfolio of a finance ops analyst who builds his own software" width="100%"></p>

The portfolio of a finance ops analyst who builds his own software: one site you can read in a minute, plus a snowy 3D camp you can walk through.

<p align="center"><img src=".github/readme/figures.svg" alt="15 projects on show, 3 hand-built visual engines, 22 tests on the API guard rails" width="760"></p>

**Live:** [zachbienstock.com](https://zachbienstock.com)

## What it is

Two sites built on top of one content file:

- **Classic** (`/`, the home page): the operating statement. A fast, reading-first site whose hero checks every live project from your browser as the page loads.
- **3D basecamp** (`/?3d`): a snowy scene where a dog guides you between landmarks. It is off the classic page for now, but `/?3d` still opens it full page.

![The 3D basecamp: a low-poly guide animal in a snowy clearing at dusk, with landmarks for Projects, About, Experience, Life, Skills and Contact](public/work/basecamp.webp)

Each mode ships as its own chunk (a separate download) with its own stylesheet, so they never share a document and the classic site stays fast.

## How it works

```mermaid
flowchart LR
  content["One content file<br/>every fact on the site"] --> classic["Classic site"]
  content --> camp["3D basecamp"]
  content --> ai["AI assistant<br/>rate limited"]
  robot["Robot records<br/>demo clips"] --> classic
  classic --> live["Visitor's browser checks<br/>each project is live"]
```

## Why it's interesting

- **One source of truth.** Every fact lives in `src/content/portfolio.js`. The classic site, the 3D camp and the AI assistant all read it, so nothing drifts.
- **Hand-built visual engines, no libraries.** A WebGL shader gradient, split-flap letter drums and a pencil-note generator, all in `src/classic/engines/`.
- **A live status line.** The hero pings each project straight from the visitor's browser and times the answer, so "it's live" is shown, not claimed.
- **An AI assistant with guard rails.** Both serverless functions are rate-limited per visitor, with 22 tests covering the limits and input caps.
- **Demo clips recorded by a robot.** One click on a GitHub Action opens each project's live site in a headless browser (a browser with no screen) and records fresh clips. The Work section plays them on a 3D laptop:

<p align="center">
  <img src="public/demos/hookline-laptop.webp" alt="Recorded visit: the Hookline landing page" width="32%">
  <img src="public/demos/unearth-laptop.webp" alt="Recorded visit: the unearth upload screen" width="32%">
  <img src="public/demos/wakerush-laptop.webp" alt="Recorded visit: the Wake Rush landing page" width="32%">
</p>

## Built with

<img src=".github/readme/stack.svg" alt="Built with React 19, TypeScript, Tailwind v4, Motion, three.js, React Three Fiber, Vite, Vercel and GitHub Actions" width="860">

The 3D camp also uses cannon-es for physics.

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
| `src/classic/lib/pings.ts` | The live check: `HEAD` requests in `no-cors` mode, timed in the browser. |
| `src/hub/`, `src/journey/` | The 3D mode (React Three Fiber). |
| `scripts/capture/` | The robot that records the demo clips in `public/demos/`. |
| `public/work/` | Screenshots of the live sites (cover, full page, phone). |
| `DESIGN.md` | Both identities: palette, type, signatures, what each one refuses. |

## Little things worth knowing

- Press <kbd>W</kbd> (or open `/?work`) for **Show the work**: pencil notes across the page explaining how each piece is built.
- <kbd>⌘</kbd>/<kbd>Ctrl</kbd>+<kbd>K</kbd> or <kbd>/</kbd> opens the palette. Anything it can't find, it offers to ask the AI.
- Project sheets are linkable: `/#work/fieldsense`.

---

Built by Zach Bienstock · [zachbienstock.com](https://zachbienstock.com)
