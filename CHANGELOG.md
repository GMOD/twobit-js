## [6.0.15](https://github.com/GMOD/twobit-js/compare/v6.0.14...v6.0.15) (2026-12-26)

### Bug Fixes

- A sequence name like "constructor" that is not in the file read at a garbage offset instead of returning undefined ([67a9d2f](https://github.com/GMOD/twobit-js/commit/67a9d2f10738e76e7ce190dc7468f4abe75275d6))
- A truncated file gave a sequence shorter than the range asked for, or a TypeError ([5bbae5a](https://github.com/GMOD/twobit-js/commit/5bbae5a69a1f90af1766c63d5d941c8596b88eda))

### Chores

- Drop the vitest benchmark ([32d7bbf](https://github.com/GMOD/twobit-js/commit/32d7bbf76ee6db144941d657ee303792c7ce112a))
- Drop persisted checkout credentials and the publish job's cache ([3c446a8](https://github.com/GMOD/twobit-js/commit/3c446a8a260a22f4f821a1564bab2873f432230d))

### Documentation

- Npm trust needs --allow-publish and npm 11.15 ([bce2ee7](https://github.com/GMOD/twobit-js/commit/bce2ee77b1bca8e787196f73fa94c00bfd4ffca0))

### Other Changes

- Rewrite AI-writing tropes in README and docs ([492f1da](https://github.com/GMOD/twobit-js/commit/492f1dafc3a6b1b13ec5127688d6f8b7c771eed0))
- Restore wording the tropes rewrite changed without a trope ([5c76521](https://github.com/GMOD/twobit-js/commit/5c76521085987c5ed60b06549b44e248846074f5))
- Trim README, move read-path detail to the API doc ([ebe0f7e](https://github.com/GMOD/twobit-js/commit/ebe0f7ecba9771b5d00558be48d6c389233d3286))
- Bump deps, drop unused dev deps and stale ignores ([69845c2](https://github.com/GMOD/twobit-js/commit/69845c23a48eac0d06ee5efe514497eaf9cd073d))

## [6.0.14](https://github.com/GMOD/twobit-js/compare/v6.0.13...v6.0.14) (2026-10-11)

### Tests

- Fail when docs/api.md misses a public member or export ([4593b73](https://github.com/GMOD/twobit-js/commit/4593b73ad3e45685eb1edb98639b3d4ea8773699))

## [6.0.13](https://github.com/GMOD/twobit-js/compare/v6.0.12...v6.0.13) (2026-10-08)

### Bug Fixes

- Size the index read by typical names, not by the longest a name can be ([e908bff](https://github.com/GMOD/twobit-js/commit/e908bff8479436827e54da1f5f4c97c97f78898f))
- The second index read reaches the first record, so long names cost one more read ([d7d1310](https://github.com/GMOD/twobit-js/commit/d7d13103970bec14d113a0a560bb13136a25d283))

### Chores

- Render only the commit subject, and link the commit ([46333cd](https://github.com/GMOD/twobit-js/commit/46333cd7afc4869102e95c87120b24645dcbacbc))
- Create a GitHub release for each published tag ([0f6c317](https://github.com/GMOD/twobit-js/commit/0f6c317ffb28b38f116eb585c248f5d5e632b2fe))
- Enforce type strippability in tsconfig ([306a403](https://github.com/GMOD/twobit-js/commit/306a40392fb897f8da3c8b47ed66d63642b163b6))
- Keep agent worktrees out of the toolchain's way ([121b86d](https://github.com/GMOD/twobit-js/commit/121b86da8202bdc7e8c26498a6c6b762e0384c46))
- Drop dead eslint ignores, and clean the bench build dirs ([3add5ff](https://github.com/GMOD/twobit-js/commit/3add5ffae1d28b55c62c42d72f4d7c52413cc036))
- Align the bench script with the other repos ([ef03c17](https://github.com/GMOD/twobit-js/commit/ef03c17d96ade1f8dfa15a192d37a6b88449743f))

### Documentation

- Trim the README and move the API reference to docs/api.md ([ad9d372](https://github.com/GMOD/twobit-js/commit/ad9d37206311be6301a8a140033701203b1160f3))
- Put the API prose in the active voice ([11cd6e3](https://github.com/GMOD/twobit-js/commit/11cd6e3346a7ae48b282dcbec40b5e5af65c62ba))
- Correct the release command in CONTRIBUTING, and its voice ([5661dd4](https://github.com/GMOD/twobit-js/commit/5661dd47211e0b8223c0936b51fcad6faea59343))
- Describe the release gate CONTRIBUTING actually runs ([ce23a11](https://github.com/GMOD/twobit-js/commit/ce23a111f5878c82023ecc091426cdeb33b58c09))
- Suggest @gmod/range-cache-filehandle for remote files ([f71377f](https://github.com/GMOD/twobit-js/commit/f71377f485ef3b697c9df7040f1b399d1d426829))
- Say what the read pattern actually is before recommending the range cache ([176f1d1](https://github.com/GMOD/twobit-js/commit/176f1d11f7eb77702c4f31aec0499c1f278e48bd))

### Tests

- Assert the read pattern the README describes ([afd0811](https://github.com/GMOD/twobit-js/commit/afd0811aa3adcc58a468b465e2ba9bb587fb659b))

## [6.0.12](https://github.com/GMOD/twobit-js/compare/v6.0.11...v6.0.12) (2026-08-10)

### Chores

- Drop eslint-plugin-unicorn
- Type-check the tests and enforce prettier, as @gmod/bam does
- Let npm publish stop auto-correcting repository.url
- Exempt our own packages from the release quarantine
- Bump pnpm/action-setup to v6.0.10
- Run the test suite as `pnpm test --run`
- Gate preversion on format:check, as CI does
- Gate preversion on typecheck too, as CI does
- Converge package.json on the shape its siblings use

### Other Changes

- Revert "chore: converge package.json" — the CHANGELOG prettier step ([d503c87](https://github.com/GMOD/twobit-js/commit/d503c876bbc5c6c648f560fe622162eec8ed5eb8))

## [6.0.11](https://github.com/GMOD/twobit-js/compare/v6.0.10...v6.0.11) (2026-08-01)

### Bug Fixes

- Build-both-branches.sh used yarn and defaulted to a master branch

### Chores

- Sha-pin actions, take pnpm version from packageManager, node 24
- Pin pnpm via the `packageManager` field, so local pnpm and CI agree
- Share one eslint-plugin-unicorn opt-out list across the repos
- Turn off unicorn/prefer-early-return across the repos
- Replace standard-changelog with git-cliff for changelog generation
- Drop unused documentation tooling and the dead es5 tsconfig

### Documentation

- Mark breaking changes in the generated changelog
- Correct release instructions and note getSequenceSizes' read count

### Refactoring

- Extract a once() memo helper, tighten types and the magic error

## [6.0.10](https://github.com/GMOD/twobit-js/compare/v6.0.9...v6.0.10) (2026-07-25)


### Bug Fixes

* remove stale workflow query link from CI badge ([099bcf4](https://github.com/GMOD/twobit-js/commit/099bcf4de21fd3b2309b6fdcdfd57c3e47b756e0))
* respect mask boundaries inside N blocks ([317e161](https://github.com/GMOD/twobit-js/commit/317e1616e9357b7a233680808498cfac5601ce77))
* update CI badge to reference publish.yml workflow ([5e74f62](https://github.com/GMOD/twobit-js/commit/5e74f62b25fa084b5ab9803a86e2f784fba7d158))

## [6.0.9](https://github.com/GMOD/twobit-js/compare/v6.0.8...v6.0.9) (2026-05-19)

## [6.0.8](https://github.com/GMOD/twobit-js/compare/v6.0.7...v6.0.8) (2026-05-19)

## [6.0.7](https://github.com/GMOD/twobit-js/compare/v6.0.6...v6.0.7) (2026-05-18)

- Docs only: add a RemoteFile/browser usage example; document getSequence's case/N encoding and edge-case behavior (undefined seqName, regionStart past end, clamped regionEnd, negative-start throw) ([25af4cb](https://github.com/GMOD/twobit-js/commit/25af4cbefff354d9c0235d76dba108aa990919a7))

## [6.0.6](https://github.com/GMOD/twobit-js/compare/v6.0.5...v6.0.6) (2026-05-18)


### Bug Fixes

* add non-null assertions for noUncheckedIndexedAccess compliance ([2c89248](https://github.com/GMOD/twobit-js/commit/2c89248e316ac137b8c742da2f3157748a56b5a3))
* handle regionStart past sequence end and clean up ([676bc7c](https://github.com/GMOD/twobit-js/commit/676bc7ccfb209aa8133f05cf0ae918977a60dd27))


### Performance Improvements

* drop the BigInt64 DataView polyfill; `getBigUint64`/`getBigInt64` are native on the es2022 target this project compiles to — a companion speculative-read optimization for `getSequenceRecord` also landed in this range but was reverted before release in favor of three precise reads, so no behavior changed there ([1f85804](https://github.com/GMOD/twobit-js/commit/1f8580428f17b9bc1b74ccd39aef3b4a71aba115), reverted by [ba9562d](https://github.com/GMOD/twobit-js/commit/ba9562d49add36eee0b5102d319bd0a695500867))

## [6.0.5](https://github.com/GMOD/twobit-js/compare/v6.0.4...v6.0.5) (2026-04-27)

## [6.0.4](https://github.com/GMOD/twobit-js/compare/v6.0.3...v6.0.4) (2026-04-27)

- Docs only: fix a broken README code example and README return types that said `any`; JSDoc cleanup ([5e22568](https://github.com/GMOD/twobit-js/commit/5e2256885ddcfb323eff50fee30e2a7682f0a0b3))

## [6.0.3](https://github.com/GMOD/twobit-js/compare/v6.0.2...v6.0.3) (2026-03-31)

## [6.0.2](https://github.com/GMOD/twobit-js/compare/v6.0.1...v6.0.2) (2026-03-28)


### Bug Fixes

* fix `this.version` being set from the magic-number offset instead of the version field (introduced in 4.0.0, present through 6.0.1), and remove the now-redundant `detectEndianness` method (`getHeaderData` already validates the magic number and reads the version). The wrong value only fed the index-buffer size estimate for v1 (64-bit-offset) `.2bit` files — the per-entry decode itself read the correctly-parsed `header.version` — and the estimate's generous per-name over-allocation meant this was not observed to cause failures in practice ([0e1fd4a](https://github.com/GMOD/twobit-js/commit/0e1fd4ab99ddef8e3f5325a7322b98d8b65bb5fc))


### Performance Improvements

* consolidate the three overlapping-read record parsers into a single `getSequenceRecord` that does three targeted reads ([d0b8c43](https://github.com/GMOD/twobit-js/commit/d0b8c4357733d91793d5dd689342ca22b0ffab93))
* replace the O(n) overlapping-block scan with a binary search ([d0b8c43](https://github.com/GMOD/twobit-js/commit/d0b8c4357733d91793d5dd689342ca22b0ffab93))
* batch N-block/mask-block reads into `Uint32Array` views instead of per-element `DataView` calls, and decode sequence bytes in aligned runs instead of one base at a time ([d0b8c43](https://github.com/GMOD/twobit-js/commit/d0b8c4357733d91793d5dd689342ca22b0ffab93))
* `getSequenceSize` now reads only the 4 bytes it needs instead of 8 ([d0b8c43](https://github.com/GMOD/twobit-js/commit/d0b8c4357733d91793d5dd689342ca22b0ffab93))

## [6.0.1](https://github.com/GMOD/twobit-js/compare/v6.0.0...v6.0.1) (2025-05-13)


### Bug Fixes

* emit `dist/package.json` with `{"type": "commonjs"}` so the CJS build isn't misparsed as ESM after the `"type": "module"` switch in 6.0.0 ([1cc6ed3](https://github.com/GMOD/twobit-js/commit/1cc6ed36f776ef404d339a447928df6612ca5a2e))

# [6.0.0](https://github.com/GMOD/twobit-js/compare/v4.0.1...v6.0.0) (2025-04-30)


### BREAKING CHANGES

* switch to `"type": "module"` with explicit dual `import`/`require` conditions in `exports`, so `dist/` and `esm/` are consumed correctly by CJS and ESM callers respectively
* bump `generic-filehandle2` to v2
* compile with TypeScript's `allowImportingTsExtensions`/`rewriteRelativeImportExtensions`, so source imports use `.ts` extensions directly

([eba9966](https://github.com/GMOD/twobit-js/commit/eba99668a26d1a421a0412178e3dc51ec08871e1))

## [4.0.1](https://github.com/GMOD/twobit-js/compare/v4.0.0...v4.0.1) (2024-12-12)

# [4.0.0](https://github.com/GMOD/twobit-js/compare/v3.0.1...v4.0.0) (2024-12-12)


### BREAKING CHANGES

* migrate from `generic-filehandle`/`buffer` to `generic-filehandle2`, whose `filehandle.read` returns a `Uint8Array` from `read(length, position)` instead of a Node `Buffer` from `read(buffer, offset, length, position)`; anyone passing a custom filehandle implementation needs to update it to the new signature
* drop the `buffer` polyfill dependency; sequence-name decoding now uses `TextDecoder` instead of `Buffer#toString`

([ffd526a](https://github.com/GMOD/twobit-js/commit/ffd526ac5acbc545f7f3e7e66423bf33d3cd17b2))

## [3.0.1](https://github.com/GMOD/twobit-js/compare/v2.0.1...v3.0.1) (2024-11-10)

- Refactor only: replace the `tinyMemoize` decorator (which took an `any`-typed class argument) with explicit per-method promise caching on `getHeader`/`getIndex` that clears itself on rejection, so a failed read can be retried rather than permanently caching the error ([abb4d52](https://github.com/GMOD/twobit-js/commit/abb4d520b5f565d5e9f3a5ecf611d5b37c82b3cf))

## [2.0.1](https://github.com/GMOD/twobit-js/compare/v2.0.0...v2.0.1) (2024-08-09)


### Bug Fixes

* import `Buffer` explicitly instead of relying on a bundler's automatic global polyfill, fixing `Buffer is not defined` under bundlers that don't provide one automatically (e.g. webpack 5, Vite) ([a0b9116](https://github.com/GMOD/twobit-js/commit/a0b91160e3472a305dd860054fb631f5261c8417))

# [2.0.0](https://github.com/GMOD/twobit-js/compare/v1.1.14...v2.0.0) (2024-08-09)

- Remove @gmod/binary-parser

## [1.1.14](https://github.com/GMOD/twobit-js/compare/v1.1.13...v1.1.14) (2022-07-18)

- Update generic-filehandle 2->3

<a name="1.1.13"></a>

## [1.1.13](https://github.com/GMOD/twobit-js/compare/v1.1.12...v1.1.13) (2022-03-30)

- Publish src directory for better source maps

<a name="1.1.12"></a>

## [1.1.12](https://github.com/GMOD/twobit-js/compare/v1.1.11...v1.1.12) (2021-12-14)

- Remove es6-promisify dependency

<a name="1.1.11"></a>

## [1.1.11](https://github.com/GMOD/twobit-js/compare/v1.1.10...v1.1.11) (2021-12-14)

- Typescriptify codebase and add esm build

<a name="1.1.10"></a>

## [1.1.10](https://github.com/GMOD/twobit-js/compare/v1.1.9...v1.1.10) (2019-10-06)

- Small refactor of `filehandle.read()` to make it more robust

## [1.1.9](https://github.com/GMOD/twobit-js/compare/v1.1.8...v1.1.9) (2019-05-25)

- Dependency updates for stability

## [1.1.8](https://github.com/GMOD/twobit-js/compare/v1.1.6...v1.1.8) (2019-04-04)

- Add @babel/runtime-corejs2 as a runtime dependency

## [1.1.7](https://github.com/GMOD/twobit-js/compare/v1.1.6...v1.1.7) (2019-04-03)

- Use core-js to polyfill Object.values instead of polyfill library

## [1.1.6](https://github.com/GMOD/twobit-js/compare/v1.1.5...v1.1.6) (2019-04-03)

- Change some settings so that babel runtimes do not collide

## [1.1.5](https://github.com/GMOD/twobit-js/compare/v1.1.4...v1.1.5) (2019-04-03)

- Fix some devDeps

## 1.1.4

- Updated to use babel7 and easier polyfills

## 1.1.3

- Bump versions to avoid some warnings

## 1.1.2

- Use @gmod/binary-parser

## 1.1.1

- Use babel-plugin-transform-runtime
- Use all unsigned ints

## 1.1.0

- Add support for 64-bit offsets

## 1.0.2

- Fix memory allocation

## 1.0.1

- Add browser support

## 1.0.0

- Initial version with basic twobit parsing
