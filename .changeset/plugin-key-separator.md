---
"ai-plugin-marketplace-manager": patch
---

## Refactoring

* The key that de-duplicates patches per marketplace and plugin no longer uses a NUL separator, which keeps the bundled `dist/main.js` plain text. Inputs, outputs and commits are unchanged.
