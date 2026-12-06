---
name: explainer-video-system
description: Use when designing or producing a talking-head explainer/YouTube video with animated overlays — plans the system, builds locked reusable templates, then fills them per video. Brand-agnostic.
---

# Explainer video system (16:9, talking head + animated overlays)

A complete method for videos where a presenter talks to camera (the A-roll) and animated cards, data, diagrams and transitions appear around them. It is brand-agnostic: bring your own colours, fonts and logo. It covers what to build, where everything goes on screen, how it should move, and how to keep every future video identical in quality without redesigning.

Read `references/elements.md` (every element with geometry and motion), `references/qa-checklist.md` (review before anything ships) and `references/lessons.md` (mistakes to avoid). Use `references/shotlist-template.json` for planning.

## The core idea

1. **Design once, lock it, then only fill it in.** Build each element as a template whose words and numbers come from a content file. After approval, lock the template files (checksums) and save a reference frame of each one (goldens). Every later video only changes content. Any edit to a template fails the check.
2. **The A-roll is the master clock.** The presenter's footage plays from start to finish and carries the voice. Each animated shot replaces the picture for its time range and is rendered on top of the live footage frames for that range (the face bubble shows the real person talking). Then captions, sound effects, music and loudness are applied over the whole timeline.
3. **Two signature motifs.** Pick two recognisable ways that primary elements appear (for example "assemble from particles" and "scan-line reveal"). Every headline, number and card enters by one of them; supporting text simply fades and rises. Two motifs used consistently make a brand. Ten effects make noise.
4. **Holds stretch, motion doesn't.** Each template has a settled "hold" window. When a shot is longer or shorter, stretch or shrink only the hold, never the entrance or exit animation.

## Step 1: define the brand tokens

- Two modes: dark and light, each with a background, ink, muted ink, accent and a 3-stop gradient.
- One accent for the call-to-action button only.
- Type: one sans family (400–800) and one mono for small labels. Bundle the font files with the templates; never depend on web fonts at render time (missing fonts silently change every frame).
- Minimum text size 28 px at 1920×1080.
- Logo files for light and dark. Product and partner names appear as their logos (official files, with permission), never as typed or recoloured text.
- A living background per mode (subtle grid with a slow swell, a sparse star field in dark mode). Light mode stays clean: no floating particles.

## Step 2: build the element set

Build every element in `references/elements.md`. The minimum set for a 10–20 minute video:

- **Openers and structure:** hook card, chapter card with progress line, name tag, captions, YouTube end screen, short end card for social cut-downs.
- **Talking-point cards:** frosted card beside the presenter, headline card, list card.
- **Data:** big number, two-bar comparison, ring/percentage, line chart with a marker, table with one highlighted row, source tag.
- **Explainers:** flow diagram (inputs → engine → output), step rail (3 steps), old-vs-new comparison, checklist of two cards, quote card, product screen / screen-recording frame with cursor, click and zoom, AI-assistant prompt card.
- **Presenter layouts:** bubble, full frame, split left, split right, screen-share with the bubble in the corner.
- **Emphasis:** punch-in, punch-out, highlight + dim the rest, hand-drawn circle, outline box, callout.
- **Transitions:** plain cut (default), scan wipe (chapter change), slide push (step to step), particle dissolve (before → after), whole-slide dust sweep (once per video), through-the-glass (summary → detail), into the presenter's footage and out of it (particle burst from the bubble), quick blink (list beats).
- **Sound:** a small library of named effects with cue times per template (see elements.md → Sound).

## Step 3: the production pipeline

Build these tools, or ask Claude to build them, once:

- `render scene`: loads a template headless (e.g. Playwright/Chromium), fills content, feeds the A-roll frame for every output frame, renders at 1080p/30 fps with 2-sub-frame motion blur, stretches the hold to the shot length, and **runs a layout audit first**. The audit checks: text past the safe edges, overflow, text under the minimum size, text within 12 px of the face bubble, content clipped by its card. It refuses to render on a failure.
- `captions`: word timestamps → one-line chunks (max 6 words / ~32 characters, break after punctuation and pauses) → transparent overlay plus an .srt for the platform.
- `build video`: validates the shot list (known scenes, no overlaps, minimum lengths, transition budget, end screen last and 5–20 s), renders shots, overlays them on the A-roll, overlays captions, mixes the voice with sound cues and optional ducked music, normalises to about −14 LUFS / −1 dBTP.
- `verify`: checks the template lock and compares every scene's settled frame with its golden. Run it before every video.
- `list fields`: prints the fillable selectors per scene so content can be written without opening the code.

## Step 4: the gated process (so nobody waits 20 minutes for a wrong video)

Two ways in: **script first** (write the script with every visual cue anchored to an exact phrase, film it, then align cues to the transcript) or **footage first** (transcribe, understand, plan after the fact). Both go through the same gates. At each gate a separate reviewer agent checks the work against a rubric before the person sees it:

1. **Brief**: purpose, where it plays, the one action, every number/date/list/acronym/product with timestamps, 3–5 hero moments.
2. **Visual plan**: a beat every 6–10 s of speech, anchored to phrases, each with the scene and why it beats a generic card. Approval 1: brief + plan.
3. **Storyboard**: one settled still per shot over the real footage, with what is being said. About a minute to make. Approval 2.
4. **Draft**: rendered at half size, reviewed frame by frame against the plan before anyone sees it. Approval 3.
5. **Final**.

### Pacing and transition rules (enforce them in code)
- Readable or it doesn't go in: after content is fully in, it holds ≥ 2.5 s + ~1 s per 3.5 words. No animated shot under 3 s.
- Never speed up motion to fit; stretch or shrink only the hold.
- Full-screen scenes join cleanly or leave ≥ 2 s of presenter between them (no flicker).
- Transitions connect real scenes, ≤ 3 per minute, never back to back; never an empty screen.
- Generic cards are capped (≈ 2 per minute, ≤ 2 in a row); the most specific element wins.
- Shots start 0.2–0.5 s before the phrase they illustrate.
- Block leftover sample content automatically.

### Leniency
Editors choose freely among approved elements. When something new would clearly serve a moment better, they build it from the closest approved template inside the brand system, tag it NEW in the storyboard, and it needs approval before any final.

## Step 5: making a video (commands)

1. Inputs: A-roll, transcript/script, every number with its source.
2. Run verify.
3. Get word timestamps.
4. Mark the script: hook line, chapter breaks, numbers, lists, before/afters, how-it-works moments, product moments, call to action.
5. Map marks to elements (elements.md "Use when"). Obey pacing and rotation (below).
6. Write the shot list and content. Keep replacement text close to the template's length.
7. Check the face crop on one still.
8. Draft render (half size), watch all of it, fix shots individually, final render.
9. Deliver the video, the .srt, the chapter list and the list of numbers with sources.

## Pacing and rotation rules

- First 5 s: the hook card promises the outcome.
- Something changes on screen every 6–10 s. Long talking stretches get a layout change, a punch-in or a frosted card.
- A finished card holds at least 2 s, or 1 s per 3 words.
- Never the same element twice in a row. After 2–3 animated cards, return to the presenter full frame. Most of the video is the presenter.
- Most changes are plain cuts. Special transitions are rare and mean something: scan wipe only at chapters, dust sweep once per video, footage in/out once or twice per chapter.
- Switch dark/light only at chapter breaks.
- Three motion speeds only: fast 0.35 s, normal 0.6 s, slow 1.2 s. Nothing under 0.3 s.

## Honesty rules

- Every real number carries a source. Illustrative numbers carry "EXAMPLE DATA". Placeholders never ship.
- Keep numbers believable and consistent across the video.
- Third-party logos only from official files and within the owner's trademark terms.
- The presenter is always real footage. Never a stand-in photo of the person.

## Before shipping

Run `references/qa-checklist.md` end to end.
