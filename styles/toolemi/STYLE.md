# Toolemi: "the detective's notebook in the fog"  (استایل تولمی)

For talk-style explainers on society, psychology, economics, philosophy, religion and politics (Persian first, any language works). Ideas are *investigated*: a clue is pinned,
linked with red thread to a claim, and wrong theories are struck out. 9:16, built on the Inside Out engine (canvas 2D, no 3D, no graphics card needed).

## Look
- **World:** dark fog-night, vertical gradient `#10172C → #0B1020 → #070A16`, slow drifting mist, one warm light pool top-left, fixed grain. Light mode (sometimes): paper-cream `#F4EEE0`, same shapes in navy ink (`bg(t, true)`, shot flag `light: true`).
- **Palette:** night `#0B1020` · navy `#141A33` · slate mist `#2A3A4A` · light mist `#A9BCC6` · fog white `#E8EEF0` · **amber `#F2B33D` (the accent: one key word / number per beat)** · old amber `#C1884C` · **brick red `#B6402E` only for clues, thread and rejection** · paper `#E9DFC8`.
- **Type (all SIL OFL, in `fonts/`):** Shabnam Bold = captions and tags · Lalezar = titles and big numbers · SG Kara Light = figure labels and notes ("شکل ۱ · ...") · Vazirmatn = Latin names, sources, small UI text. Numbers: Latin digits (54, 24,483). Names of researchers: ALWAYS in English with the real spelling.
- **Line-art:** thin white (`#E8EEF0`) or amber glowing lines, never filled shapes; fills are translucent navy only to keep lines readable. Glow = three strokes (wide faint, medium, thin bright), no shadowBlur (fast).
- **No realistic people.** Researchers are faceless line-art portraits on paper cards (real photos only with a licence the author confirms).

## Motion
Slow push-in (5-8 %) during each shot, **no flashes or punches**; a **mist wipe** (0.7 s) opens every shot; line-art **draws itself** (`draw-on`), one idea = one figure; counters count up with Lalezar;
thread draws from clue to claim; a wrong claim gets a red line drawn through it. Pop-ins are soft (0.3 s). Sounds: soft room tone, paper, pin, low "thud" for a verdict (the cue types in `cues` are quiet: gain 0.2-0.5).

## Captions
Dark translucent rounded box (`rgba(8,12,26,.76)`), Shabnam Bold 62 px, ONE amber word with an underline, bottom (y 1585). 1-4 words per caption; Persian is right-to-left, Latin names stay one unit (`Bella DePaulo`).

## Components (`src/core/toolemi.js`)
`bg(t, light)` fog · `mistWipe(lt)` · `glow(path, col, w, p, L)` · `art.head / spiral / person({hat|glasses|cap}) / gavel / magnifier / flask / room / eye / gauge / heart / coin / pages / qmark` ·
`dots(x,y,w,h,k)` people grid · `bar()` glowing bar · `num()` Lalezar counter · `text()` · `tag(s,x,y,size,'dark'|'amber'|'red'|'paper')` · `card()` paper evidence card (torn edge, pin) · `pin()` ·
`thread(a,b,p,sag)` red thread · `fig(label,from,to,p)` figure label with leader line · `claim(s,x,y,p)` struck-out theory · `stamp('رد شد',x,y)`. `src/shots.js` shows each in use (14 shots).

## Scene recipes (pick one per beat)
1. **A question / a thought:** `art.head` draws, `art.spiral` inside, `fig('شکل ۱ · ...')`.
2. **A source:** two `researcher()` cards (see shots.js), thread between them, year as red `tag`.
3. **A number:** `num()` counts up, label `tag('...','dark')`; a group = `dots()`.
4. **A comparison:** two `bar()`s, dashed baseline, `thread` + red `+4` tag.
5. **Wrong idea:** `claim('...')` then `p` 0→1 draws the red strike; or `redX()` over an icon; verdict `stamp()`.
6. **A set of actors:** `art.person` with accessories on the board, `tag` under each.
7. **End card:** brand name in Lalezar (amber glow), Latin name tag, heart, "همراه شو".

## Rules
- One accent colour per beat. Red only means clue / thread / rejection. At most ~6 elements on screen. Keep everything above y 1450 (the caption zone).
- Every shot is timed to spoken words with `Wd('word', line)`; the shot list never shows something before it is said.
- Start a new video: `node scripts/faceless.mjs new toolemi my-video`, keep `core/`, rewrite `script.json` and `src/shots.js`, run `words.py` on the recording, render with `render_parts.mjs`.
- Render time: heavy on a 1-core sandbox (about 2 fps: ~12 min for 72 s); a normal PC with several cores is much faster.
