# React Hook Form and React Multiple Image Form Manager

[Commitkin](https://www.commitkin.com) runs the [image manager’s package typecheck](https://github.com/commitkin/demo-react-multiple-image-form-manager) against this historical change so maintainers can see its effect. This independent demo retains the original MIT license. Please leave the comparison open.

[PR 13394](https://github.com/react-hook-form/react-hook-form/pull/13394) introduced the component without exporting it at the root. [PR 13596](https://github.com/react-hook-form/react-hook-form/pull/13596) added that explicit export on July 14, 2026. It took precedence over the type re-exported through `./types`. Both source revisions declare 7.81.0. The change shipped in [7.82.0](https://github.com/react-hook-form/react-hook-form/releases/tag/v7.82.0).

| Demo | React Hook Form source |
| --- | --- |
| main | [937828856fc5](https://github.com/react-hook-form/react-hook-form/tree/937828856fc5bab74a61b5eba03de248c4aca20b) |
| fieldarray | [2f7c1c5cdf57](https://github.com/react-hook-form/react-hook-form/tree/2f7c1c5cdf57cc9185554542f8118fdbf382032a) |
| Separate control | fieldarray plus only the [src/fieldArray.tsx change in PR 13619](https://github.com/react-hook-form/react-hook-form/commit/ab77353c6617c14c53f9548d556f81f60e5e0875) |

The demo contains the source, build inputs, MIT license and prebuilt dist. It omits upstream automation and removes the Husky prepare hook for offline packing. We keep this explanation in .github so npm excludes it from each tarball.

To rebuild on Node 26.14.0 with pnpm 11.7.0, run `pnpm install --ignore-scripts --frozen-lockfile`, `pnpm run clean` and `pnpm run build:modern`. Run both `node scripts/rollup/assert-esm-exports.mjs` and `node scripts/rollup/assert-cjs-exports.cjs`, then `npm pack --offline` with npm 11.21.3. The control exports a type alias alongside the component. That fix addressed [issue 13618](https://github.com/react-hook-form/react-hook-form/issues/13618) and shipped in [7.84.0](https://github.com/react-hook-form/react-hook-form/releases/tag/v7.84.0).
