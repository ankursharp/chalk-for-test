# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm test          # lint (xo) + tests with coverage (c8 ava) + type-check (tsd)
npx ava test/chalk.js  # run a single test file
npm run bench     # performance benchmarks via matcha
```

There is no build step — the source files are the published files.

## Architecture

Chalk is an ESM-only Node.js terminal string styling library with zero runtime dependencies. All dependencies (`ansi-styles`, `supports-color`) are vendored into `source/vendor/`.

### Core flow

`source/index.js` exports a `chalk` singleton and a `Chalk` constructor. When you access a style property (e.g. `chalk.red`), a getter dynamically builds a **styler chain** — a linked list of `{ open, close, openAll, closeAll, parent }` nodes — using the ANSI codes from `source/vendor/ansi-styles/`. Calling the resulting function runs `applyStyle()`, which:

1. Walks the styler chain to assemble `open` and `close` strings.
2. Calls `stringReplaceAll()` (`source/utilities.js`) to replace every occurrence of the close code inside the input — preventing color bleed from nested styles.
3. Wraps the result: `open + string + close`.

Color level (0–3) controls downsampling: Truecolor → 256-color → 16-color → none.

### Key files

| File | Role |
|------|------|
| `source/index.js` | Chalk factory, chainable builder, style application |
| `source/utilities.js` | `stringReplaceAll` (nested-style fix) and `stringEncaseCRLFWithFirstIndex` (macOS color-bleed fix for `\r\n`) |
| `source/vendor/ansi-styles/index.js` | Raw ANSI escape codes; RGB/Hex→ANSI conversion |
| `source/vendor/supports-color/index.js` | Terminal capability detection (env vars, TTY, CI flags) |
| `source/index.d.ts` | TypeScript definitions; `index.test-d.ts` is the type test file run by `tsd` |

### Private state conventions

Three symbols (`GENERATOR`, `STYLER`, `IS_EMPTY`) are attached to builder functions as private properties to avoid polluting the public API. The builder is a function whose prototype is set to the Chalk prototype via `Object.setPrototypeOf()`, enabling the chainable `chalk.red.bold(...)` pattern.

### Tests

Six test files in `test/` cover style application, nesting, multiple arguments, level overrides, the `.visible` modifier, and no-color environments. XO enforces linting; `tsd` validates the TypeScript definitions.
