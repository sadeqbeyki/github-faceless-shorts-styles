# faceless-shorts-fa: style packs (3D)

Style packs for the Persian-ready fork of the faceless-shorts skill: **deep-dive**, **night-file**, **tall-tale** (three.js 3D styles; Persian right-to-left captions and Vazirmatn already patched in).
The skill downloads them on demand: `node scripts/faceless.mjs styles add deep-dive` (it reads `stylesRepo` in `skill.config.json`; or pass `--from <this repo URL | folder | archive>`).

Layout: `styles/<style>/{STYLE.md, style-sheet.png, example/}` - the same as inside the skill.

Third-party: three.js (MIT, in each `example/vendor/`), Vazirmatn font (SIL OFL 1.1, `fonts/Vazirmatn-OFL.txt`).
