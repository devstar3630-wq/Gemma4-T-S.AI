# T&S.AI — Personalized ToS & Privacy Risk Analyzer (Gemma 4)

Personalized, plain-English analysis of terms-of-service and privacy policies — not a static database.

- **Live analysis** by Gemma 4 (`gemma-4-26b-a4b-it` / `gemma-4-31b-it` via Google AI Studio API), prompt-engineered against a fixed risk rubric. No fine-tuning.
- **Personalized**: pick the risk categories you care about (Financial Risk, Data Privacy, Rights Waived, Cancellation/Refund) — analysis is scoped to only those.
- **Literacy-calibrated**: Simple / Standard / Detailed explanations of the same clauses.
- **Vision input**: photograph or upload pictures of a paper document; Gemma reads and analyzes them.
- **Live re-analysis**: change your settings after a run and re-analyze — the primary differentiator vs. static graders (ToS;DR) and one-shot summarizers.

## Run it

Single static file — no build, no backend. Open `index.html` in Chrome, or serve the folder with any static host. See `PRD.md` for the full product requirements document.

> Informational only — not legal advice. Generated fresh from your document, not a static database.
