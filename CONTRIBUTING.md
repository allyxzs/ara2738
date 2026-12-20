# Contributing to ARA 2738 — Fauna Guide · River Fish

Thank you for improving this local-first, trilingual (EN/PT/ES) fauna-guiding agent for river fish.

## Principles
- **Local-first:** no accounts, tracking, or network calls for core features; visitor notes stay on the device unless explicitly exported.
- **Trilingual parity:** every user-facing string and document section exists in English, Portuguese (pt-BR), and Spanish with equal meaning.
- **Guide responsibly:** identification must show confidence, viewing advice must avoid disturbance, and sensitive locations must never be published.

## Development
1. Open `index.html` directly in a browser; there is no build step.
2. Keep the page usable offline on riverbanks and readable in bright sunlight.
3. Run the tests before committing:

```bash
node tests/run.mjs
```

All tests must pass. If file layout changes, update `tests/run.mjs` and CI together.

## i18n parity checklist
- [ ] EN/PT/ES strings updated together
- [ ] README.md, README.pt-BR.md, README.es.md in sync
- [ ] docs/guide.md updated in all three languages
- [ ] Species, habitat, and behaviour terms checked in each language

## Commits and pull requests
Use clear imperative messages, explain the guiding rationale, and report the `node tests/run.mjs` result.

## Reporting issues
Include browser, language, habitat or species involved, steps to reproduce, and expected versus actual behaviour.
