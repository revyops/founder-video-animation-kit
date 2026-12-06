# QA checklist (run before anything ships)

## Automatic (must pass)
- [ ] Template lock and golden frames verify cleanly.
- [ ] Layout audit passes on every shot: nothing past the safe edges, no overflow, nothing under the minimum size, nothing within 12 px of the face, nothing clipped by its card.
- [ ] Shot list validates: no overlaps, minimum lengths, transition budget, end screen last and 5–20 s, video ≥ 25 s if it has an end screen.
- [ ] Loudness about −14 LUFS integrated, true peak ≤ −1 dBTP.

## Watch the draft end to end
- [ ] Hook in the first 5 s promises the outcome.
- [ ] Face bubble: whole head and chin inside, real footage, in sync with the voice.
- [ ] Every card appears on the words it illustrates (starts ~0.3 s before the key word).
- [ ] No card covers the presenter's face or hair. Overlays on footage are light frosted cards.
- [ ] Captions: one line, ≤ 6 words, only the spoken word highlighted, finished words plain, no full-gradient lines, no collision with the name tag or cards.
- [ ] Gradient on payoff words only; one highlighted thing per card.
- [ ] No element repeats twice in a row; most time is the presenter full frame.
- [ ] Transitions: special ones rare and meaningful; nothing glitches at the start or end (no pops, no lingering particles, no residue at the edges, no scan line parked at the bottom).
- [ ] Every number is real with a source tag, or labelled EXAMPLE DATA. No placeholders. Numbers consistent across the video.
- [ ] Logos are official files; company names appear as logos, not typed text.
- [ ] Sound: effects are accents under the voice; music never fights the voice.
- [ ] End screen leaves room for the platform's elements; captions off there.

## Deliver
- [ ] Final video (1080p, 30 fps or the A-roll's rate), .srt, chapter list (first at 0:00, each ≥ 10 s), list of numbers with sources.
