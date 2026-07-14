---
"eve": patch
---

`withEve` now resolves the real location of the `eve` binary for the generated Vercel service build command instead of hardcoding `<app>/node_modules/eve/bin/eve.js`. In a workspace where the package manager hoists `eve` to the repo root, that hardcoded path does not exist and the deploy failed with `Cannot find module .../node_modules/eve/bin/eve.js`. The command now points at wherever `eve` is actually installed, falling back to the previous path when resolution is unavailable.
