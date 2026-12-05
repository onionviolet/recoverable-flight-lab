# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
- Primary: the student team planning a university engineering project, and their faculty advisor. README: "for the team and our faculty advisor to argue over before anyone buys parts."
- Secondary: public visitors who open the Pages site to understand the project and submit questions or ideas through GitHub issues (contributors need a GitHub account).
- The site is the optional ideaboard in `workspace/`, not the planning product. The repo's Markdown plans are the product.

## Product Purpose
The repo is a planning product for a student rocket, glider and drone project. Nothing has been built or flown. It holds plans, open questions and the evidence needed before building, organized as numbered gates (G0 rocket, D0 drone) that close on reviewed test records.
The published site is an optional extra (decided 2026-09-21) for exploring and presenting selected ideas: a procedural 3D concept (stow wings, cutaway, explode), a spatial board of connected question cards, a logic map from question to evidence, a guided tour, and a review desk that plans a first session. It is not the canonical plan, not a gate authority and not engineering approval.
Project success: a teammate can point to a component, explain its function, show its evidence and name its failure behavior. Site success: a first-time visitor can explain the aspiration, pick a module, follow its biggest unknown to a possible answer, test, decision condition and evidence status, and see how to contribute. USER-VISION: "Explanations come before tools."

## Positioning
Evidence discipline. Aspirations are kept verbatim and tagged with engineering status. Renders, simulations and cards never count as test results, and a planned or rendered flight is never reported as an actual flight.

## Operating Context
- Markdown is canonical: STATE.md, USER-VISION.md, docs/ROADMAP.md, docs/DRONE-TRACK.md, docs/REGISTERS.md. The site reads snapshots in `public/sources/` and never edits decisions.
- Visitors' board edits autosave in their own browser, with JSON export and import and an optional OneNote shortcut. Edits do not reach other visitors or the repo.
- Public route for questions and ideas: GitHub issue forms; maintainers record accepted items in the Markdown owners.
- Deploy: manual "Publish workspace to Pages" workflow on `main` (tests, build, deploy); pushes do not auto-deploy. Vite app with Three.js.
- Current blocker: G0 and D0 are open; no first demonstration, budget, reviewer or test site is picked.

## Capabilities and Constraints
- Site: Board, Logic map, 3D tour, Review desk, Project/Start here. Local proposals (questions, hypotheses, experiments, decisions) are editable; canonical source records are read-only. Presentation order holds up to 5 stops. Review briefs copy or download as Markdown.
- Out of scope: accounts, cloud sync, shared editing. No analytics, CDN, remote textures, fonts or photographs. The private whiteboard photo is never an asset. The earlier rejected showcase site, its assets and prompts must not be reused.
- Safety line: commercial certified motors through a qualified mentor only; no custom engines, propellant recipes or ignition procedures.
- Known gaps: 3D chunk about 590 kB before gzip; no full accessibility or touch pass; no owner visual acceptance; the folding-wing path is illustrative and unvalidated.
- No license (all rights reserved).
- Terms: G0, D0, gate, ideaboard, logic map, review desk, canonical plan, Flightory Stallion, Neuronaut NX-2.

## Brand Commitments
- Name: "Recoverable Flight Lab" (page title "Recoverable / Flight Lab").
- Voice: playful in tone, exact about claim status ("tone can be playful; claim status must remain exact").
- Binding visual preference recorded in USER-VISION, not expanded here: OLED-black and charcoal with high-contrast connection labels; a space backdrop is a preference, not a claim of orbital capability. Wings must stow inside the cylinder in any depiction.

## Evidence on Hand
- Real: the planning docs, the verbatim vision (7 to 8 ft, 1 ft diameter, folding wings, detaching glide nose), the G0 first-article review sheet, dated source and simulator audits, and 49 passing software tests with live-verified deploys (software evidence only).
- Absent, do not fabricate: CAD, prototype, flight model, validated aerodynamics, flight results, team names, a selected mission, platform, budget, advisor or reviewer.

## Product Principles
1. Plan before product: the repo's Markdown owns decisions; the site presents them and never changes them.
2. Claims carry their status: every concept, estimate, simulation or measurement is labeled, and visuals never imply flight or validation that has not happened.
3. Explanations before tools: a new visitor understands the aspiration first, then explores the evidence trail.
4. Local-first, no surprises: edits stay in the visitor's browser and are recoverable; shared discussion goes through reviewed GitHub issues.
5. Ambition and honesty together: impressive, while showing exactly what is unproven.

## Accessibility & Inclusion
No stated standard. README lists a full accessibility and touch pass as incomplete; phone-width and 320 px checks exist. [open]
