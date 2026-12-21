# Contributing to ARA 2802 — Archivist · Civilizations

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Ground rules
- **Local-first:** `index.html` works offline; no network calls, accounts, tracking, or external assets; data stays in `localStorage`.
- **i18n parity:** every string, fact, quiz question, item, and term in EN, PT, and ES; keep the three READMEs in sync.
- **Archival rigor:** respect provenance and original order, cite fonds/series/item precisely, flag archival silences and access restrictions, and never present copies as originals.
- **Accessibility:** viewport meta, semantic landmarks, keyboard focus, readable contrast.

## Development
1. Open `index.html` directly; no build step.
2. Edit in that single file, keeping the data structure tests expect.
3. Run before every commit:

```sh
node tests/run.mjs
```

CI runs the same command. It checks viewport, tool hooks, `localStorage`, EN/PT/ES coverage, no network APIs, required files, and data shape.

## Pull requests
One focused change per PR; new facts/items/terms in all three languages; update `docs/guide.md`, `examples/scenarios.md`, and `CHANGELOG.md` when behavior changes.

## Português (resumo)
Local-first, paridade EN/PT/ES, rigor arquivístico (proveniência, ordem original, citações precisas) e `node tests/run.mjs` antes de enviar.

## Español (resumen)
Local-first, paridad EN/PT/ES, rigor archivístico (procedencia, orden original, citas precisas) y `node tests/run.mjs` antes de enviar.
