# Knip source-mapping ignores `outDir` from project references

Minimal reproduction of knip reporting all source files as unused when the
workspace's root `tsconfig.json` is a project-references shell (no `outDir` of
its own) and `outDir` lives in a referenced config such as `tsconfig.lib.json`.

This is the standard Nx workspace layout (`tsconfig.json` holds references,
`tsconfig.lib.json` holds build compiler options).

## Layout

- `packages/lib` — library. Root `tsconfig.json` references `tsconfig.lib.json`
  which is where `outDir: "./dist"` lives.
- `packages/consumer` — imports `@scope/lib`, `@scope/lib/flat`, `@scope/lib/sub`.

## Reproduce

```
pnpm install
pnpm --filter @scope/lib exec tsc -p tsconfig.lib.json   # build dist
pnpm knip --no-config-hints
```

### Actual

All 6 `packages/lib/src/**/*.ts` files reported unused, even though the
consumer imports them via three `exports` subpaths.

```
Unused files (6)
packages/lib/src/flat/a.ts
packages/lib/src/flat/b.ts
packages/lib/src/flat/index.ts
packages/lib/src/sub/index.ts
packages/lib/src/sub/nested/index.ts
packages/lib/src/sub/nested/value.ts
```

### Expected

Zero unused files — all are reachable from the consumer's imports via the
`package.json#exports` map.

## Root cause

Knip's source-mapper (`util/load-tsconfig.js`, called once from
`graph/build.js`) reads `outDir` from a single file:
`join(dir, options.tsConfigFile ?? 'tsconfig.json')`.

It follows `extends` (via `get-tsconfig`) but does **not** walk `references`.
So when `outDir` only lives in a referenced config, the source-mapper sees
`outDir = undefined` and never rewires `dist/**/*.js` → `src/**/*.ts`. The
dist chain is traversed via `.d.ts` files, and the source files are never
marked as reached.

## Workarounds

Either of these fixes the report:

1. Add `"compilerOptions": { "outDir": "./dist" }` to the root
   `packages/lib/tsconfig.json`. Diff:

   ```diff
    {
   +  "compilerOptions": { "outDir": "./dist" },
      "files": [],
      "include": [],
      "references": [{ "path": "./tsconfig.lib.json" }]
    }
   ```

2. Run `knip --tsConfig tsconfig.lib.json` (root-level flag, applies to every
   workspace — only usable if every workspace has the same filename).

Both are duplicative of info already declared in `tsconfig.lib.json` via the
reference.

## Suggested fix

When the root workspace `tsconfig.json` has `references` but no `outDir`,
consider resolving `outDir` from the referenced config(s) for source-mapping
purposes — similar to how the TypeScript plugin already walks `references` for
dependency extraction.

## Environment

- knip 6.4.1
- typescript 5.9.3
- pnpm 10.14.0
- Node 22
