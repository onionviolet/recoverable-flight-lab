# Recoverable Flight Lab

A planning repo for a student rocket, glider and drone project. **Nothing here has been built or flown yet. It's plans, questions and the evidence we'd need before building.**

## Huh?

A few of us want a university engineering project that looks impressive, that we can explain, and that we can recover and demo again. The original sketch was a 7 to 8 foot rocket whose wings fold inside the body and swing out, with the nose coming home as a glider. I'm not going to pretend that's one weekend of work, so this repo breaks it into small reviewable steps. It's for the team and our faculty advisor to argue over before anyone buys parts.

## The fun parts

- **Two tracks, one lab.** A rocket/glider/recovery path and a drone path (FPV, endurance, mapping, autonomy). They share measurement and simulation work but are not one vehicle.
- **Gates, not vibes.** Each track has numbered evidence gates (G0 for rocket, D0 for drone). A gate closes on a reviewed test record, not on a render or a nice-looking card.
- **A first-review sheet.** [`docs/G0-FIRST-ARTICLE-REVIEW.md`](docs/G0-FIRST-ARTICLE-REVIEW.md) compares three possible first demos (manual inert wings, a sensing bench, synthetic drone-log analysis), so the first meeting is "pick one" instead of "so, what are we doing?"
- **My aspirations stay labeled as aspirations.** [`USER-VISION.md`](USER-VISION.md) keeps the original whiteboard idea verbatim, and every element is tagged with its engineering status.
- **An optional ideaboard.** [`workspace/`](workspace/) is a spatial board with a procedural 3D model of the concept (stow the wings, cutaway, explode view), connected question cards and a logic map from question to evidence. Edits stay in your browser. Live at [onionviolet.github.io/recoverable-flight-lab](https://onionviolet.github.io/recoverable-flight-lab/).
- **A simulator audit.** [`docs/OPEN-SOURCE-AUDIT-2026-09-08.md`](docs/OPEN-SOURCE-AUDIT-2026-09-08.md) and [`docs/SIMULATOR-DEVELOPMENT-SPEC.md`](docs/SIMULATOR-DEVELOPMENT-SPEC.md) cover whether to extend, fork or build a simulator.
- **Safety line.** Commercial certified motors through a qualified mentor only. No custom engines, propellant recipes or ignition procedures live here.

## How?

Markdown files are the plan, and they win any disagreement. [`STATE.md`](STATE.md) says where things stand, [`docs/ROADMAP.md`](docs/ROADMAP.md) and [`docs/DRONE-TRACK.md`](docs/DRONE-TRACK.md) own the tracks, and [`docs/REGISTERS.md`](docs/REGISTERS.md) owns decisions and risks. The site in `workspace/` is a Vite app with Three.js that reads snapshots of those docs. It doesn't update decisions.

## Run it

You only need to run anything if you want the ideaboard. Reading the plans needs nothing. Node 22 is what CI uses.

1. Install and start it:
   ```bash
   cd workspace
   npm ci
   npm run dev -- --port 4174
   ```
2. Open http://127.0.0.1:4174.
3. Run the checks (data, persistence, geometry, presentation and workflow tests):
   ```bash
   npm test
   ```
4. Build it, with the GitHub Pages subpath if you want the production version:
   ```bash
   GITHUB_PAGES=true npm run build
   ```

There's also a Playwright smoke test, `node tests/browser/smoke.mjs`. It needs Playwright and Chromium installed separately, and the details are in [`workspace/README.md`](workspace/README.md).

## Jank

- G0 and D0 are both still open. We haven't picked a first demonstration, budget, reviewer or test site, so the [first-review record](docs/REGISTERS.md#first-review-record) is blank.
- No CAD, no prototype, no simulation of the folding vehicle, no flight results.
- The 3D wing stow is an illustration. There's no validated folding path.
- The site's 3D chunk is around 590 kB before gzip, and it hasn't had a full accessibility or touch pass.

Questions and ideas go through GitHub issues, see [`CONTRIBUTING.md`](CONTRIBUTING.md). Agents should start with [`AGENTS.md`](AGENTS.md).

## License

None, all rights reserved. There's no LICENSE file yet and picking one is still on the to-do list. Three.js and Vite (both MIT) keep their own licenses.
