# faceless-shorts-fa: style packs

Style packs for the Persian-ready fork of the faceless-shorts skill:
- **toolemi** (2D, "the detective's notebook in the fog"; dark navy + amber line-art): the channel style
- **deep-dive**, **night-file**, **tall-tale** (three.js 3D styles; Persian right-to-left captions and Vazirmatn already patched in)

The skill downloads them on demand: `node scripts/faceless.mjs styles add toolemi` (it reads `stylesRepo` in `skill.config.json`; or `--from <repo URL | folder | archive>`).
Layout: `styles/<style>/{STYLE.md, style-sheet.png, example/}`, the same as inside the skill.
Third-party: three.js (MIT, in each 3D `example/vendor/`), fonts under the SIL OFL (`fonts/`).
