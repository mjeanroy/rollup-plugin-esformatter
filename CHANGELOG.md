# Changelog

## 3.2.0 (2026-12-19)

- Support rollup 5.x.
- Dependency upgrades.

## 3.1.0 (2023-10-15)

- Support rollup 4.x.
- Dependency upgrades.

## 3.0.0 (2022-10-26)

- Support rollup 3.x.
- **Breaking:** drop support for Node < 14.

## 2.1.0 (2022-10-26)

- Dependency upgrades.

## 2.0.1 (2020-03-22)

- Rollup 1.x is supported again: the peer dependency is now `^1.0.0 || ^2.0.0`.
- Declare the supported Node versions (>= 10) in the `engines` field of `package.json`.

## 1.0.1 (2020-03-22)

- Declare the supported Node versions (>= 6) in the `engines` field of `package.json`.

## 2.0.0 (2020-03-21)

- Support rollup 2.x.
- **Breaking:** drop support for rollup 1.x (restored in 2.0.1).
- **Breaking:** drop support for Node < 10.

## 1.0.0 (2020-03-21)

- **Breaking:** drop support for rollup < 1.0.0.
- **Breaking:** remove the deprecated `sourceMap` (camelCase) option: use `sourcemap` instead.
- **Breaking:** drop support for Node < 6.

## 0.8.0 (2020-03-21)

- Upgrade esformatter to 0.11.x.
- Dependency upgrades.

## 0.7.0 (2019-01-16)

- Add rollup (< 2) as a peer dependency.

## 0.6.0 (2019-01-15)

- Support rollup 1.x (use the `renderChunk` hook instead of the deprecated `transformBundle`), while keeping compatibility with rollup < 1.
- Deprecate the `sourceMap` (camelCase) option in favor of `sourcemap`.
- Dependency upgrades.

## 0.5.0 (2017-12-30)

- Support rollup >= 0.53: read the `sourcemap` option from the output options.
- Fix: the plugin no longer mutates the options object it is given.

## 0.4.0 (2017-08-27)

- Support the new rollup `sourcemap` (lowercase) option.
- Sourcemap generation can be enabled or disabled in the plugin options.
- Expose the plugin name.
- Remove the `lodash` dependency.
- Dependency upgrades.

## 0.3.0 (2017-05-10)

- Dependency upgrades.

## 0.2.0 (2017-05-04)

- Exclude unnecessary files from the npm package.
- Dependency upgrades.

## 0.1.0 (2016-12-03)

- Initial release: run esformatter on the final bundle, with optional sourcemap generation.
