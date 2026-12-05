# Vendored files

Copied unmodified from Second Helping's vendor folder (the arcade hall's prebuilt engine), and not covered by this project's own license:

| Files | From | License |
| --- | --- | --- |
| `strata-kit.js`, `strata-loader.js` | [Strata](https://github.com/Preponderous-Software/strata) 0.7.0 | MIT |
| `hall-engine.js`, `hall-engine.wasm`, `hall-walk.js`, `hall-controls.js` | The arcade hall (Stephenson-Software/arcade) | Stephenson Software Non-Commercial, see `LICENSE-arcade.md` |

These copies are pinned in `web/strata-kit/SOURCES` (Strata at `web/strata-kit/PIN`, the hall files at an arcade commit). `web/strata-kit/update.sh` re-fetches them and `tools/check-strata-web.sh` (run in CI) fails if they drift.
