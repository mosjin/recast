# Changelog

## [0.24.5](https://github.com/mosjin/recast/compare/v0.24.4...v0.24.5) (2026-12-14)


### Bug Fixes

* don't parenthesize comments on object destructuring assignments ([#1129](https://github.com/mosjin/recast/issues/1129)) ([1947cde](https://github.com/mosjin/recast/commit/1947cde07915d7f699faa8a7508d02aaebadcdca))
* don't stack source indentation before JSX closing tags ([#1454](https://github.com/mosjin/recast/issues/1454)) ([96747ce](https://github.com/mosjin/recast/commit/96747cec11fc44c02b149f1e7412ab2faecb8b6f))
* parenthesize ?? when it is combined with || or && ([202d1b7](https://github.com/mosjin/recast/commit/202d1b74061154126234964e2c5205cf0f413931))
* parenthesize `??` when it is combined with `||` or `&&` ([ed67bcf](https://github.com/mosjin/recast/commit/ed67bcfcd1f3c009b2836751038ba0ce4fd88818))
* **patcher:** keep a space between a reprinted node and an adjacent + or - ([#1480](https://github.com/mosjin/recast/issues/1480)) ([3b9d486](https://github.com/mosjin/recast/commit/3b9d48676b1138d2f1ab4173de9296a618c8bc82))
* preserve dangling comments when reprinting containers ([#1450](https://github.com/mosjin/recast/issues/1450)) ([f993267](https://github.com/mosjin/recast/commit/f99326787f7959c8ce497dca324fe8c0c2c0a054))
* preserve import alias changes when reprinting ([3ebb7af](https://github.com/mosjin/recast/commit/3ebb7af4112164b705dcfd384fff8139f8b6527b))
* preserve multiline template values when reprinting changed blocks ([#1449](https://github.com/mosjin/recast/issues/1449)) ([813e822](https://github.com/mosjin/recast/commit/813e8221136a8b93ddbf364639288c7bc12bb70d))
* preserve newlines after interpreter directives ([#1470](https://github.com/mosjin/recast/issues/1470)) ([ea122b1](https://github.com/mosjin/recast/commit/ea122b16c3bbdb10f99342b533c72c3e8f2e3ac5))
* print newline after "&lt;" when first type parameter has a leading line comment ([#1453](https://github.com/mosjin/recast/issues/1453)) ([9535a21](https://github.com/mosjin/recast/commit/9535a218e358cc6f2bcab605e39ffb59e38bfa3a))
* **printer:** keep a space between nested + and - unary operators ([#1479](https://github.com/mosjin/recast/issues/1479)) ([d59ae07](https://github.com/mosjin/recast/commit/d59ae0781de5b9e48d4d06537da6468302ef6c9a))
* **printer:** parenthesize a superclass that is not a left-hand-side expression ([#1485](https://github.com/mosjin/recast/issues/1485)) ([7c03018](https://github.com/mosjin/recast/commit/7c030181219c9bce96bef0411d7fdd5c0bffad09))
* **printer:** preserve significant JSX whitespace around expressions when reprinting elements ([ea0e976](https://github.com/mosjin/recast/commit/ea0e97676b15de6e8ef3dd65ec1aabb6f0a0dff2))
* **printer:** preserve significant JSX whitespace around expressions when reprinting elements ([acb8883](https://github.com/mosjin/recast/commit/acb88837bfd4dd62c8df1b462b79e92a180b1234))
* reprint import specifiers when alias syntax changes ([2ea5abb](https://github.com/mosjin/recast/commit/2ea5abb09d4ba054078cccc45241cda5232e1f26))
* reprint nodes whose children share source ranges ([647f792](https://github.com/mosjin/recast/commit/647f792163bc0baf7bd459ef2cf44d638aba0908))
* respect the ecmaVersion option instead of hardcoding ES6 ([a8c182a](https://github.com/mosjin/recast/commit/a8c182a0c9285daa735ff02637efc0430571d1f6))
* respect the ecmaVersion option instead of hardcoding ES6 ([cc71e00](https://github.com/mosjin/recast/commit/cc71e00cd8142a1801ae4c6d46f989977c78231f))
* trim template literal quasis in default exports ([#1469](https://github.com/mosjin/recast/issues/1469)) ([502553e](https://github.com/mosjin/recast/commit/502553e97a32b2a7986692311b3d90de7e38104f))


### Performance Improvements

* **patcher:** speed up findChildReprints ([#1468](https://github.com/mosjin/recast/issues/1468)) ([c593816](https://github.com/mosjin/recast/commit/c59381666d4869ca2a81731a43368fa314c35c6d))

## [0.24.4](https://github.com/benjamn/recast/compare/v0.24.3...v0.24.4) (2026-12-07)


### Bug Fixes

* preserve newlines after interpreter directives ([#1470](https://github.com/benjamn/recast/issues/1470)) ([ea122b1](https://github.com/benjamn/recast/commit/ea122b16c3bbdb10f99342b533c72c3e8f2e3ac5))
* **printer:** keep a space between nested + and - unary operators ([#1479](https://github.com/benjamn/recast/issues/1479)) ([d59ae07](https://github.com/benjamn/recast/commit/d59ae0781de5b9e48d4d06537da6468302ef6c9a))
* trim template literal quasis in default exports ([#1469](https://github.com/benjamn/recast/issues/1469)) ([502553e](https://github.com/benjamn/recast/commit/502553e97a32b2a7986692311b3d90de7e38104f))


### Performance Improvements

* **patcher:** speed up findChildReprints ([#1468](https://github.com/benjamn/recast/issues/1468)) ([c593816](https://github.com/benjamn/recast/commit/c59381666d4869ca2a81731a43368fa314c35c6d))

## [0.24.3](https://github.com/benjamn/recast/compare/v0.24.2...v0.24.3) (2026-11-09)


### Bug Fixes

* preserve dangling comments when reprinting containers ([#1450](https://github.com/benjamn/recast/issues/1450)) ([f993267](https://github.com/benjamn/recast/commit/f99326787f7959c8ce497dca324fe8c0c2c0a054))
* preserve multiline template values when reprinting changed blocks ([#1449](https://github.com/benjamn/recast/issues/1449)) ([813e822](https://github.com/benjamn/recast/commit/813e8221136a8b93ddbf364639288c7bc12bb70d))

## [0.24.2](https://github.com/benjamn/recast/compare/v0.24.1...v0.24.2) (2026-11-08)


### Bug Fixes

* don't parenthesize comments on object destructuring assignments ([#1129](https://github.com/benjamn/recast/issues/1129)) ([1947cde](https://github.com/benjamn/recast/commit/1947cde07915d7f699faa8a7508d02aaebadcdca))
* don't stack source indentation before JSX closing tags ([#1454](https://github.com/benjamn/recast/issues/1454)) ([96747ce](https://github.com/benjamn/recast/commit/96747cec11fc44c02b149f1e7412ab2faecb8b6f))
* print newline after "&lt;" when first type parameter has a leading line comment ([#1453](https://github.com/benjamn/recast/issues/1453)) ([9535a21](https://github.com/benjamn/recast/commit/9535a218e358cc6f2bcab605e39ffb59e38bfa3a))

## [0.24.1](https://github.com/benjamn/recast/compare/v0.24.0...v0.24.1) (2026-11-08)

### Bug Fixes

- keep `type` and `typeof` on Flow import specifiers when reprinting ([#1447](https://github.com/benjamn/recast/pull/1447))
- parenthesize `??` when it is combined with `||` or `&&` ([#1442](https://github.com/benjamn/recast/pull/1442))
- parenthesize update expressions in optional chains ([#1448](https://github.com/benjamn/recast/pull/1448))
- preserve import alias changes when reprinting ([#1445](https://github.com/benjamn/recast/pull/1445))
- reprint nodes whose children share source ranges ([#1445](https://github.com/benjamn/recast/pull/1445))
- respect the `ecmaVersion` option instead of hardcoding ES6 ([#1441](https://github.com/benjamn/recast/pull/1441))
- wrap dangling if consequents in braces when printing an outer else ([#1446](https://github.com/benjamn/recast/pull/1446))
- **printer:** preserve significant JSX whitespace around expressions when reprinting elements ([#1440](https://github.com/benjamn/recast/pull/1440))
- **types:** correct TypeScript declarations for per-context trailing comma options ([#1444](https://github.com/benjamn/recast/pull/1444))
