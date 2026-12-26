# Working on pick-util

Edit the CommonJS entry point in `index.js` and add regression cases to `test.js`.

Keep the key-list and predicate forms distinct. The first flattens nested key lists and tests membership with the shared keyInObj helper. The second iterates allKeys with an optional callback context. Cover inherited properties and missing keys in both modes.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. The suite uses Mocha.

Run `npm run build` separately to verify the Rollup UMD bundle in `umd/`. Make changes in the source and regenerate the bundle.
