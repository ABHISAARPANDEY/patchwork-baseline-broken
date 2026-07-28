# patchwork-baseline-broken
An `openai@^3` app that also contains a deliberate pre-existing type error
(`src/broken.ts`). Used to test Patchwork's **baseline guard**: verify must NOT
blame the migration for a repo that doesn't compile to begin with.
