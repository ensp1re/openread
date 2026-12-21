<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# OpenRead

Paste an article URL, read it in a calm, typeset page. No accounts, no database. Product rules: [docs/PROJECT.md](docs/PROJECT.md); evidence behind every reading value: [docs/RESEARCH.md](docs/RESEARCH.md).

## Commands

- Setup: `pnpm install` then `pnpm exec playwright install chromium`
- Dev: `pnpm dev` (http://localhost:3000)
- Checks: `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build`, `pnpm test:e2e` (builds and starts on port 3219)
- Real articles over the network: `pnpm test:live`, or `LIVE=1 pnpm test:e2e`
- Pre-commit (Husky): lint, typecheck, unit tests

## Project rules

- Reading values (sizes, leading, widths, colors) live only as CSS variables in `src/app/globals.css`. Change a value there and update its V- reference; never hardcode one in a component.
- Any theme color change must keep body text 10–15:1 and secondary ≥ 4.5:1; `e2e/accessibility.spec.ts` must stay green.
- Bump `PARSER_VERSION` (src/constants/files.ts) whenever a parser's output changes or DOMPurify is upgraded: parsed documents are cached in IndexedDB and would otherwise keep old sanitizer output.
- Extracted HTML is untrusted: everything rendered with `dangerouslySetInnerHTML` goes through DOMPurify (`src/lib/extract/parse-article.ts`, `src/lib/pasted-article.ts`).
- Server fetches go only through `fetchPage` in `src/lib/extract/fetch-page.ts`, which blocks private networks. Don't add another fetch path for user URLs.
- TypeScript layout: named types in `src/types/<domain>.ts`, finite values as `as const` objects in `src/constants/<domain>.ts` with unions derived in types.
- No feature that needs an account or server-side storage (INV-1). No paragraph-dimming or bionic modes (V-40).

<!-- harness:start (installed by harness-bootstrap; keep project notes outside these markers) -->
## How to work here

1. Start every session with `python3 scripts/harness.py status`. It shows the current task and the next step. `COMMAND -h` shows the options.
2. Do only what the user asked. `status` says which steps need the user's approval.
<!-- harness:end -->
