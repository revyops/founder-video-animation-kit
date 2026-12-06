# Element catalog (1920×1080)

Coordinates are pixels at 1920×1080. "Motif A" = your particle/assemble motif, "Motif B" = your scan reveal. Speeds: fast 0.35 s, normal 0.6 s, slow 1.2 s.

## Screen geometry

| Zone | Position |
|---|---|
| Action safe | 5% inset: x 96–1824, y 54–1026 |
| Title safe | 10% inset: x 192–1728, y 108–972 |
| Face bubble | 260 px circle, bottom-left at (90, 750). Mirror bottom-right only for screen-share. |
| Face keep-out | bubble + 12 px. No text, no card edge inside it. |
| Content area (bubble on) | x 420–1728, y 108–860. May extend left over the bubble column only above y 720. |
| Caption band | y 880–980, centred, max width ~1300 |
| Name tag | left 120, top ~620 (always above the caption band) |
| End screen | brand block left (x 140–820); right side empty for platform elements (one 16:9 video slot ~900×506, one subscribe circle ~300) |

## Presenter

- **Bubble**: cut from the live A-roll, zoomed so the whole head and chin sit inside with a little room. Thin ring in the accent colour, soft shadow. Never a photo stand-in.
- **Full frame**: the A-roll itself. Overlays go on the empty side of the frame as frosted white cards; never dark panels over footage, never over face or hair.
- **Split left / right**: rounded window ~840×820 with a gradient edge and slow drift; content on the other side.
- **Screen-share**: recording window large, bubble bottom-right.
- Layout changes animate the camera box between states (~0.8 s, cubic in-out).

## Openers and structure

| Element | Use when | Design | Motion |
|---|---|---|---|
| Hook card | first 5 s | centred mono label + 2-line headline (payoff in gradient) + one sub-line | headline Motif A from the floor, sub-line rises at +0.8 s |
| Chapter card | each chapter | 5-part progress line across the top (done parts full, current part fills through the chapter, numbers only), big gradient chapter number + 2-line title + sub-line | number Motif A falling from its segment, title Motif B, exits up before content |
| Name tag | presenter's first full-frame shot | frosted white panel, 10 px gradient edge on the left, name ~88 px, title line ~46 px with the company logo | panel opens left→right with a particle edge, then the edge draws down; out after ~4 s |
| Captions | whole video (off on chapter cards and end screens) | dark rounded pill, white bold ~54 px, one line, ≤ 6 words / ~32 characters | the spoken word is accent-coloured, finished words white, upcoming words dim; nothing stays highlighted; line swaps with a 0.18 s rise |
| End screen (platform) | last 5–20 s | logo (Motif A), tagline, single CTA button (accent colour, flat, no glow), URL; right side empty for platform elements | logo assembles, then text and button rise |
| End card (social) | end of cut-downs | centred logo, tagline, CTA, URL | same |

## Cards beside the presenter (frosted)

- White ~85% with background blur, radius 24, soft shadow, no dark border. Mono label with a short accent line, headline 64–72 px with one gradient phrase.
- Standard animation: panel opens left→right with a particle edge → accent line draws → label letters scramble into place → headline words rise one by one from a soft blur → a light shimmer crosses the gradient words → on exit words lift away and the panel folds closed to the left.
- Variants: headline only, stat card (number via Motif A), contact card (Motif B), list (items arrive as particle streams).

## Data

| Element | Use when | Design | Motion |
|---|---|---|---|
| Big number | one striking number | huge gradient number, mono label, one-line context, source tag or EXAMPLE DATA | number via Motif A, streaming out of the presenter's bubble |
| Two bars | comparing two values | label, grey bar vs gradient bar, values right, fixed-width digits | grey fills first, then gradient with particles raining into it; values count up |
| Ring | a share | thick ring, track + gradient arc, % in the middle, text beside | arc draws with a particle trail at its tip; % counts with it |
| Line chart | trend over time | 4 gridlines with mono labels, line + soft area fill, dashed marker + pinned label at the change | gridlines fade, line draws with a glowing tip, area fills, marker and pin last |
| Table | a list with a winner | 4 columns, 5 rows, card on the background | rows slide in; all but one dim to ~35%; a hand-drawn ellipse draws around the key number |
| Source tag | under any real number | small chip: mono "SOURCE" + publication, year | slides in with a thin vertical scan line, sitting right under the claim |

## Explainers

| Element | Use when | Design | Motion |
|---|---|---|---|
| Flow diagram | how it works | 3–4 source pills → logo hub → result card | curved lines draw, particles travel along them, hub pulses, result card Motif B |
| Step rail | a 3-step process | heading directly above a glowing rail with 3 nodes; under each node: number, title, one-line description; no boxes | a dot travels the rail; at each node the number assembles (Motif A) and the step text Motif B |
| Old vs new | changing behaviour | two panels: grey list vs ranked list | Motif B turns the grey list into the ranked one; the old panel dims |
| Checklist | features compared | two cards: grey "old way" with crosses, branded card with gradient edge and ticks | crosses draw, then ticks draw with tiny particle bursts |
| Quote | a quotable line | glass card, big gradient quote mark, punchline in gradient, attribution with a small real photo | card rises, attribution last |
| Product screen | showing your app (mock) | app window inside a soft frame | Motif B reveals it, score counts, camera pushes into one area (header fades out cleanly), outline draws, dark callout pill |
| Screen recording | real product demo | recording in a rounded frame | Motif B reveal, cursor glides to the target, click ripple, row highlights, push-in, callout |
| AI prompt card | asking an assistant | dark glass card: official assistant icon + name, user bubble, answer, result chips | question types with a caret, three thinking dots, answer streams word by word (key name in gradient), results reveal |

## Emphasis

- Punch-in: ~10% push on the footage over ~0.8 s (cosine ease), slow drift while held, ease back out. Pair with a frosted keyword card.
- Punch-out: start ~12% in, ease back to full frame to make room for a card.
- Highlight one, dim the rest to ~35%. Hand-drawn ellipse or outline box around one thing. One highlighted thing per card.

## Transitions

| Transition | Meaning | Spec |
|---|---|---|
| Cut | default | — |
| Scan wipe | new chapter, mode flip | gradient line sweeps down; the new mode appears behind it with a soft 20 px edge; the old scene below; ~1.2 s |
| Slide push | step → step | old card slides out left while fading fully; new card arrives from the right; brief blur; ~0.9 s; no residue at the edges |
| Particle dissolve | before → after line | old line breaks into fine, slightly scattered particles that fly to the new line's shape; new text focuses from a blur as they land; ~1.3 s |
| Dust sweep | whole-slide refresh, once per video | slide turns to dust left→right, drifts, settles into the next slide; new text only sharp after the dust lands |
| Through the glass | summary → detail | a small card grows into a frosted pane (accent glow while growing) that becomes the next scene |
| Into the footage | animated scene → presenter | scene breaks into dust that pours into the bubble; the bubble bursts into a ring of fine brand-coloured dust that sweeps outward in a slow spiral; the footage is revealed just behind the ring and focuses from a blur; no dots linger |
| Out of the footage | presenter → animated scene | footage blurs, the wave contracts into the bubble, particles stream out and the next scene fades in under them; ~2.3 s, no dead time, no pop at the end |
| Quick blink | list beats | 0.45 s particle hop between items |

## Sound

Named effects, short and quiet, at fixed cue times per template: soft whoosh (panels, pushes), particle burst (dust moves), shimmer (particles gathering), scan sweep, tick (ticks, highlights), small chime (headline/number lands), low thump (burst into footage), typing, click, pop (blinks), short riser (charts), glass swell. Voice leads; effects sit 16–28 dB under; music optional, ducked under the voice. Master to about −14 LUFS integrated, −1 dBTP.
