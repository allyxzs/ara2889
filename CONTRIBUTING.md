# Contributing to ARA 2889 — Heritage Guide · Genealogy

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history & heritage agent.

## Ground rules
- **Local-first:** the agent must keep working from `index.html` with no account, no server, and no network calls. Never add analytics, trackers, or remote fonts/scripts.
- **Privacy and respect:** itinerary examples must be invented. Never commit real family addresses, private-land locations, or photographs of living people without consent.
- **i18n parity:** every user-visible string must exist in English, Portuguese (pt-BR), and Spanish — in `index.html`, the READMEs, `docs/guide.md`, and `examples/scenarios.md` where applicable.
- **Heritage ethics:** guidance must respect cemeteries, protected sites, and local law — no stone rubbing or cleaning without guidance, no trespassing, no removing artefacts.

## Development
1. Open `index.html` in a modern browser, or serve the folder statically.
2. Make focused changes; keep the single-file architecture and accessible markup.
3. Run the tests before committing:

```bash
node tests/run.mjs
```

The tests verify required files, trilingual markers, the banner, and that no external resources are referenced. CI runs the same command on every push and pull request.

## Pull requests
- Describe what changed and why, in English, Portuguese, or Spanish.
- Confirm `node tests/run.mjs` passes locally.
- For place interpretation, cite the source type behind each claim and label tradition as tradition.
- Keep commits small and messages imperative ("Add …", "Fix …", "Document …").

## Reporting issues
Include the browser, selected language, and steps to reproduce. Never paste private family records into an issue.
