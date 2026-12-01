# XWaveScripting fork changes — 2026-11-29

Based on the supplied LuxAlgo Vela-pinets 0.3.5 source archive. This is the PineTS adapter, not the standalone PineTS runtime. The original `pinets` runtime peer/development dependency remains in package.json and its lockfile; its engine code is not vendored or modified here.

- README and playground branding updated; supplied XWaves and ICPress assets added.
- The sibling `XWavesChart` library supplies chart theme, chart logo overlays and the visible Vela credit. The scripting engine logic and PineTS compatibility interfaces are unchanged.
- Retained the upstream `@luxalgo/vela-pinets` package name as a local compatibility identifier. Marked the package private and disabled the upstream publishing workflow. Do not publish under the upstream name.
- Preserved the original AGPL-3.0 license verbatim. The covered combined application needs corresponding source access and appropriate license notices. Pine Script is a TradingView trademark, used only descriptively.

## Run both libraries locally

Use Node.js 24 and npm. Keep these two folders side by side. Build the chart first:

```sh
cd ../XWavesChart
npm ci
npm run build
cd ../XWaveScripting
npm ci
npm run link:chart
npm run build
npm run playground
```

Open http://localhost:5192. `link:chart` links the locally built chart and UI kit into this adapter's dependencies, avoiding the unmodified upstream npm packages. Run the link again after reinstalling dependencies. Existing imports remain compatible. This is a local development setup; for an actual npm release, choose a new authorized package namespace, update package references/lockfiles and configure publishing.

The full build and test suite could not be run in the offline execution environment. The local linking commands must be validated with installed dependencies before deployment.

## Local runtime addition — 2026-11-29

The three-library bundle includes `../XWavePinesTS`, the standalone PineTS 0.14.0 fork. Build it with `npm ci` and `npm run build:prod:all` before building this adapter. After `npm ci` and `npm run link:chart` in this adapter, run `npm run link:runtime` to resolve the local runtime instead of the upstream registry dependency, then `npm run build`. The registry lockfile is unchanged; these links are local development overrides, and must be restored after reinstalling. Integration has not been build-tested offline.
