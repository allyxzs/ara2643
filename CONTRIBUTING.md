# Contributing to ARA 2643 — Seasons Chronicler · Earthquakes

Thank you for improving this local-first, trilingual (EN/PT/ES) earth and climate agent. Code, documentation, translations and seasonal field examples are welcome.

## Ground rules

- **Local-first:** `index.html` and GitHub Pages work with no account, server, tracking or required network; notes stay in the browser until exported.
- **Trilingual parity (i18n):** every visible string and checklist exists in English, Portuguese and Spanish, updated together.
- **Honest chronology:** date observations, separate seasonal impact patterns from earthquake causation, and never claim a season or anniversary makes an earthquake due.
- **Small changes:** one topic per commit or pull request.

## Tests

```bash
node tests/run.mjs
```

Run before and after changes; CI runs the same command. Tests check files, trilingual markers and the Seasons Chronicler/Earthquakes identity.

## Workflow

Open `index.html` in all three languages, edit the smallest set of files, keep guide and scenarios consistent, run tests, and describe verification and translation choices.
