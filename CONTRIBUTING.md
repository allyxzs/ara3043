# Contributing to ARA 3043 · Myth Chronicler · Portals

Thank you for helping the chronicle grow. ARA 3043 is a **local-first, trilingual (EN/PT/ES) dreams & fantasy agent**: a single-page Myth Chronicler for the theme **Portals**, with no account, no server, and no build step. Contributions should protect that simplicity while making the myths richer, the facts sharper, and every language equally at home.

## Ground rules

- **Local-first, always.** Favourites and chronicle entries live in the visitor's browser. Do not add analytics, trackers, remote fonts, CDNs, or network calls. If a feature needs a server, it belongs in a different project.
- **i18n parity.** Every user-facing string, fact, and quiz question must exist in **English, Portuguese (pt-BR), and Spanish** with the same meaning and the same number of items. A change that adds a string in one language only is incomplete.
- **Role and theme fidelity.** New content should sound like a Myth Chronicler writing about Portals: origins, keepers, prices, laws of the other side, returns, variants, and residues. Generic fantasy filler will be asked to find its threshold.
- **Privacy.** Never commit real dream journals, real names, exported favourites, or personal notes. Fictionalise examples before they enter the repository (see `.gitignore` for the local-data patterns that must stay untracked).
- **Respect for living traditions.** Myths from real cultures deserve accuracy and credit. Prefer “inspired by” over imitation, name sources in `docs/guide.md` when a fact comes from a specific tradition, and never present invented lore as authentic folklore.

## Development

1. Clone the repository and open `index.html` directly in a browser — there is nothing to install and nothing to build.
2. Make your change in the smallest file that owns it: page behaviour in `index.html`, long-form guidance in `docs/guide.md`, worked examples in `examples/scenarios.md`.
3. If you touch any user-facing text, update all three languages in the same commit and keep the item counts identical.
4. Run the test suite before opening a pull request:

```bash
node tests/run.mjs
```

The tests check the page structure and the trilingual content. They must pass locally, and the **CI workflow** (`.github/workflows/ci.yml`) runs the same command on every push and pull request. A red CI check means the chronicle is not ready to merge, however beautiful the new myth is.

## Content contributions

- **Facts:** one verifiable, threshold-related fact per card, written as a spark for chronicling rather than a lecture. Include the same fact in EN, PT, and ES.
- **Quiz questions:** exactly three questions, each answerable from the session's own material, in all three languages.
- **Scenarios:** follow the shape in `examples/scenarios.md` — setup, session, what to try next — with Portuguese and Spanish summaries. Keep each portal's price, keeper, and residue distinct.
- **Guide text:** `docs/guide.md` is fully trilingual; mirror every section in EN, PT, and ES, in that order.

## Pull requests

- Keep each pull request focused: one feature, one myth, or one language-parity fix.
- Describe what changed, which languages were touched, and confirm that `node tests/run.mjs` passes.
- Screenshots are welcome for visual changes; check the page at a narrow mobile width as well as on desktop.
- Be kind in review. Contradictory variants are welcome in the chronicle; contradictory behaviour in the code is not.

## Reporting issues

Open an issue with the exact text or steps that misbehaved, your browser, and the language you were using. For i18n problems, quote the label in all three languages if you can — parity bugs are easiest to fix when the whole threshold is visible at once.
