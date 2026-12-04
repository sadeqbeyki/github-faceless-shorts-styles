# faceless-shorts-fa: style packs

Public style packs for the Persian-ready fork of the faceless-shorts skill. **Every public style lives here, 2D and 3D** (Persian right-to-left captions and Vazirmatn already patched in):

| style | kind | for |
|---|---|---|
| `inside-out` | 2D flat | "What happens if...?" explainers |
| `stick-story` | 2D flat | "What would you do if...?" survival steps |
| `paper-atlas` | 2D cut paper | history |
| `deep-dive` | 3D (three.js) | body / science what-if |
| `night-file` | 3D (three.js) | mysteries, true crime |
| `tall-tale` | 3D (three.js) | funny true stories |

The skill downloads them on demand: `node scripts/faceless.mjs styles add <style>` (it reads `stylesRepo` in `skill.config.json`; or `--from <repo URL | folder | archive>`).
Layout: `styles/<style>/{STYLE.md, style-sheet.png, example/}`, the same as inside the skill.

**Not here: `toolemi`.** It is the Toolemi channel's own style and lives in the channel pack repo (`github-my-channel-pack`, folder `styles/toolemi/`); it is used only for videos made for that channel.

Third-party: three.js (MIT, in each 3D `example/vendor/`), fonts under the SIL OFL (`fonts/`).
