# GitHub Copilot Instructions

You are assisting with development of this Home Assistant Lovelace custom card project.
The codebase is TypeScript + Lit and builds with Rollup.

Use these instructions as project-specific guardrails when generating, editing, or reviewing code.

## Quick reference

### Core commands

This repository uses npm, not Yarn.

```bash
npm ci
npm start            # rollup watch build, served on port 5000
npm run lint         # eslint + prettier --check
npm run typecheck
npm test
npm run build        # lint, typecheck, test, then the production bundle
```

### Primary files

- `src/text-divider-row.ts` — main element: rendering, template subscriptions, card picker entry
- `src/editor.ts` — visual editor, built on `ha-form`
- `src/config.ts` — `normalizeConfig`, which validates and defaults the raw config
- `src/actions.ts` — tap action handling on top of `custom-card-helpers`
- `src/template.ts` — live `render_template` subscriptions
- `src/styles.ts` — card styles and theme variables
- `src/types.ts` — card config and type definitions
- `tests/` — vitest + jsdom tests
- `rollup.config.js` and `rollup.config.dev.js` — production and dev build config

## Architecture and patterns

- The custom element is `custom:text-divider-row`. It works both as an entities card row and as a standalone card; keep both working.
- Prefer Lit 3 patterns and idiomatic web component structure.
- Keep configuration shape centralized in `src/types.ts`.
- `normalizeConfig` copies only the options it knows. A new option must be added there, in `src/types.ts`, in the editor schema and in the README.
- Keep `card_mod` in the normalized config; card-mod reads it from the element.
- `hass` is deliberately not a reactive property, so the divider does not re-render on every state change. Do not make it one.
- Keep feature logic in small, readable helpers instead of long monolithic methods.

## TypeScript standards

- Use strict, explicit typing; avoid `any` unless there is no practical alternative.
- Use `import type` for type-only imports where appropriate.
- Validate and narrow optional config fields before use.
- Keep `useDefineForClassFields: false` in tsconfig; Lit's decorated reactive properties break without it.

## Home Assistant integration

- Support both `perform-action` and the older `call-service` tap actions.
- Close template subscriptions when the element disconnects or its config changes.
- Existing YAML configurations must keep working. Call out any change to options, defaults or default spacing.

## Styling and UX

- Respect Home Assistant theme variables and avoid hardcoded colors when theme tokens can be used.
- The `text-divider-*` theme variables and the `.text-divider` and `.text-divider-text` class names are public: users target them from themes and card-mod.
- Ensure layouts work in both narrow and wide cards.

## Build and quality expectations

- Lint, typecheck, tests and the build must pass.
- Add or update tests in `tests/` when behavior changes.
- Do not introduce unrelated refactors in focused changes.
- If updating build tooling, keep dev and prod Rollup configs consistent.
- The version lives in `package.json` and `package-lock.json` only; `CARD_VERSION` is filled in at build time.

## Pull request guidance

- Keep PRs focused to one logical change.
- Include screenshots or short clips for visible UI/editor changes.
- Update the README when behavior or config changes.
- Call out any follow-up work explicitly instead of bundling extra scope.
- Do not change the output filename or card tag without an explicit request.
