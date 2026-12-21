# Contributing to ARA 2966 — Organizer · Moving

Thanks for helping the Organizer keep moves calm and labeled. Small, static, local-first.

## Ground rules
- **Local-first:** no accounts, tracking or network calls for user data; inventories stay in the browser.
- **Trilingual parity (i18n):** every string in English, Português (PT-BR) and Español (ES), same meaning and tone.
- **No build step:** `index.html` works opened directly or via GitHub Pages.
- **Accessible:** labeled controls, visible focus, contrast, keyboard-friendly.

## Before you commit
1. Run:

   ```bash
   node tests/run.mjs
   ```

2. Switch EN → PT → ES in `index.html`; no untranslated labels.
3. Check inventory, box labels and timeline flows on a narrow viewport.
4. Update `CHANGELOG.md` and `docs/guide.md` (all three languages) when behavior changes.

## Commits & PRs
Small imperative commits (`Add box numbering`, `Fix ES label`). PRs describe languages touched and paste `node tests/run.mjs` output.
