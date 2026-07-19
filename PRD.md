# T&S.AI — MVP Product Requirements Document

**Product:** T&S.AI — personalized terms-of-service and privacy-policy risk analyzer
**Version:** MVP 1.0 (core application only)
**Model:** Gemma 4 via Google AI Studio API (`gemma-4-12b-it`)
**Status:** Draft for build
**Scope note:** This PRD defines the functional product only. No landing page, marketing, pricing, or brand content.

---

## 1. Problem Statement

Consumers agree to terms-of-service and privacy policies they cannot realistically read. Unfavorable clauses are buried in dense legal language, and the cost of not reading them is concrete:

- A US Bank Cash+ cardholder lost $200 in earned rewards to an undisclosed cash-back expiration policy; customer support and supervisors could not reverse it because policy was rigid.
- 23andMe faced legal action for failing to clearly disclose that customer genetic data could be sold to third parties.

In both cases, a personalized, upfront risk flag — surfaced before agreeing — would have changed the user's decision.

Existing tools do not solve this:

- **ToS;DR** assigns static, crowdsourced A–E grades. Its own site acknowledges ratings are outdated; it lags behind tracked ToS changes (per ToSBack.org); scoring is inconsistent across volunteer reviewers; there is no personalization and no side-by-side organization.
- **AI summarizers** (ClearTerms, Polirizer, SummIt, iWeaver AI, Popupsmart) produce one generic summary or transparency score per document. None personalize by user-selected risk category, none adapt to reading level, and none target on-device operation.

The underlying approach is validated: Polisis/PriBot (USENIX Security 2018) demonstrated that a language model can meaningfully classify privacy-policy text (88.4% category-assignment accuracy) and answer questions about it (82% top-3 QA accuracy). We cite this as evidence the approach is sound — **not** as a claim about our own accuracy.

## 2. Target User

A consumer about to accept a financial, health, or data-sensitive agreement (credit card terms, DNA-testing privacy policy, subscription ToS) who:

- will not read the full document,
- cares about specific risks (e.g., "can I lose money?" or "who gets my data?") more than a generic grade,
- has a variable reading level for legal/financial language.

For the MVP demo, the proxy user is a hackathon judge evaluating whether the analysis is personalized, fresh, and calibrated.

## 3. Goals

1. Deliver personalized risk analysis: the user chooses which risk categories to analyze, and output is scoped to only those categories — not a one-size-fits-all grade.
2. Deliver literacy-calibrated explanations: Simple / Standard / Detailed output for the same clause.
3. Generate every analysis live from the actual document text provided — never from a cached or stale database.
4. Make Gemma 4 the reasoning core: clause identification, categorization, severity rating, and literacy calibration are all performed by the model against a fixed rubric in a single dynamically constructed prompt.
5. Demonstrate live re-analysis as the flagship differentiator: change a setting, re-run, watch the analysis change. **This is P0, not a stretch goal.** No competitor listed above offers it.
6. Be buildable by a small team with AI-assisted coding tools in a few hours: client-side only, mock data, no backend.

**Target architecture (post-MVP, explicitly not required now):** on-device/offline execution using Gemma's small model sizes, for privacy-sensitive documents. The MVP uses the hosted Gemma 4 API for reliability.

## 4. Non-Goals (Out of Scope for MVP)

| Excluded | Rationale (one line) |
|---|---|
| Live web scraping of ToS/policy URLs | Fragile parsing and legal/robots.txt risk; not needed to demo the core analysis. |
| File upload / OCR (PDF, images) | Extraction quality problems would consume build time without demonstrating differentiation. |
| Email integration (e.g., scanning ToS-update emails) | OAuth scopes and inbox access create trust risk far exceeding MVP value. |
| Browser extension packaging | Store review and packaging overhead; the web app demos the identical core flow. |
| On-device/offline inference | Target architecture, not MVP; hosted API is more reliable for a judged demo. |
| Accounts, persistence, history | No backend in MVP; nothing to persist for a demo. |
| Landing page / marketing site | This PRD covers the functional product only. |

## 5. Core User Flow

1. User opens the app (single page). Header shows product name and the in-product tagline: *"Personalized, plain-English analysis — not a static database."*
2. User provides a document: clicks **Load Example: US Bank Cash+ Terms** or **Load Example: 23andMe Privacy Policy** (auto-populates the textarea with hardcoded text), or pastes their own text.
3. User reviews personalization controls: four category checkboxes (all checked by default) and literacy level (Standard selected by default). Adjusts if desired.
4. User clicks **Analyze**. A loading state appears. The app constructs a prompt from *only* the checked categories, the selected literacy level, and the document text, and calls the Gemma 4 API.
5. Results render: one card per flagged clause (category, calibrated explanation, "why this matters," color-coded severity badge), followed by a distinct **"Rights You're Giving Up"** summary section.
6. User changes a category or literacy level. The app does **not** auto-fire; a prompt appears: *"Settings changed — re-run analysis?"* with a **Re-analyze** button.
7. User clicks **Re-analyze**. Old cards are smoothly replaced by new results reflecting the new settings.
8. Disclaimer footer is visible at all times: *"Informational only — not legal advice. Generated fresh from your document, not a static database."*
9. On any API failure, the actual error message renders inline where results would appear.

## 6. Functional Requirements

Priorities: **P0** = demo fails without it. All requirements below are P0 except FR-6's animation polish (P1).

### FR-1: Document Input

**User story:** As a user, I want to paste a document or load a realistic example in one click, so I can get an analysis without hunting for test material.

**Requirements:** A multiline textarea for pasted text; two buttons — "Load Example: US Bank Cash+ Terms" and "Load Example: 23andMe Privacy Policy" — that replace the textarea contents with the corresponding hardcoded document (see §7).

**Acceptance criteria:**
- Clicking either Load Example button populates the textarea with the full hardcoded text of that document within 100ms (local constant, no network call).
- Clicking the other example replaces the textarea contents entirely.
- Pasted free text is accepted as-is; no format validation beyond non-empty.
- If the textarea is empty, Analyze is disabled or shows an inline "Paste a document or load an example first" message — it must not send an empty request.

### FR-2: Risk Category Selection

**User story:** As a user, I want to select which risk categories I care about, so the analysis covers my concerns instead of a generic grade.

**Requirements:** Four checkboxes — **Financial Risk**, **Data Privacy**, **Rights Waived**, **Cancellation/Refund Terms** — all checked by default, each independently toggleable.

**Acceptance criteria:**
- All four are checked on page load.
- Each toggles independently without affecting the others.
- If all four are unchecked, Analyze is disabled with an inline "Select at least one category" message.
- Unchecked categories must not appear in the constructed prompt (verifiable per FR-4) and must not appear in results.

### FR-3: Literacy-Level Selection

**User story:** As a user, I want to choose how plainly the analysis is written, so I can actually understand it.

**Requirements:** Single-select control (radio group or segmented control) with **Simple**, **Standard**, **Detailed**; default **Standard**.

**Acceptance criteria:**
- Standard is selected on page load; exactly one option is selectable at a time.
- The selected level is injected into the prompt with concrete calibration instructions (Simple: short sentences, everyday words, no legal terms; Standard: plain English, legal terms allowed if immediately explained; Detailed: fuller explanation including the clause's mechanism and consequences).
- Running the same document at Simple vs. Detailed produces visibly different explanation language for the same clauses (this is a demo checkpoint — see §10).

### FR-4: Analyze Action (Gemma 4 Prompt Construction and Call)

**User story:** As a user, I want to click Analyze and get a fresh, personalized analysis of exactly the text I provided.

**Requirements:** On click, the client constructs a single prompt containing (a) a fixed analysis rubric, (b) *only* the checked categories with their definitions, (c) the selected literacy level with calibration instructions, (d) a required JSON output schema, and (e) the full document text. It sends this to the Gemma 4 API (§8) and shows a loading state until response or error.

**Acceptance criteria:**
- The prompt is built at click time from current UI state — never cached from a previous run.
- Unchecked categories are absent from the prompt string (log the constructed prompt to console for verification during judging).
- A visible loading indicator displays during the API call; Analyze is disabled while a request is in flight.
- The prompt instructs the model to return only valid JSON matching the schema in §8; the client parses it (stripping Markdown code fences if present).
- If the response is not parseable JSON after one automatic retry, the raw model output is shown with a "couldn't structure this response" notice (never a blank screen).
- This is a categorized, severity-rated, literacy-calibrated reasoning task performed by Gemma — **not** a pass-through summarization. The rubric must require the model to (1) identify specific clauses, (2) assign each to one selected category, (3) rate severity with stated criteria, (4) explain practical impact at the selected literacy level, and (5) compile the rights-waived summary. (Maps to the Gemma Integration judging criterion, §10.)

### FR-5: Results Display

**User story:** As a user, I want each risky clause shown as a clear card so I can scan what matters and how bad it is.

**Requirements:** Card-based results, one card per flagged clause. Each card shows: category label; plain-English explanation calibrated to the selected literacy level; a "why this matters" line describing practical impact; and a severity badge — **High** (red), **Moderate** (yellow), **Minor** (green). Below the cards, a visually distinct **"Rights You're Giving Up"** section summarizes waived rights (e.g., arbitration clauses, class-action waivers, data-sale consent) in the selected literacy level.

**Acceptance criteria:**
- Every card renders all four elements: category, explanation, practical impact, severity badge.
- Severity badges are color-coded red/yellow/green and labeled in text (not color-only, for accessibility).
- Cards appear only for checked categories.
- The "Rights You're Giving Up" section is visually distinct from clause cards and renders even when the Rights Waived checkbox is unchecked *only if* the model was asked for it — i.e., the section is populated from the rights-waived field in the JSON schema, which is requested on every run (it is part of the fixed rubric, not the category filter).
- If the model flags zero clauses for the selected categories, an explicit "No significant risks flagged in your selected categories" state is shown (not an empty area).

### FR-6: Live Re-Analysis on Settings Change — Primary Differentiator (P0)

**User story:** As a user, I want to change my priorities or reading level after seeing results and get a fresh analysis, so the tool adapts to me instead of showing a static grade.

**Requirements:** After a completed run, any change to category checkboxes or literacy level surfaces a non-blocking prompt ("Settings changed — re-run analysis?") with a **Re-analyze** button. Analysis never auto-fires on settings change. On re-run, old cards are replaced by new ones with a smooth visual transition (fade-out/fade-in or equivalent).

**Acceptance criteria:**
- Changing any setting post-run shows the re-run prompt within the same view; no API call fires until the user clicks Re-analyze.
- Re-running with a category removed produces results with no cards from that category.
- Re-running with a different literacy level produces recalibrated explanation text for the same document.
- Old cards never remain visible alongside new results; the transition completes without a flash of empty/broken layout. (Transition polish is P1; correct replacement is P0.)
- This flow is treated as the primary demo moment (Innovation & Impact criterion, §10) — it must work reliably on both example documents.

### FR-7: Error Handling

**User story:** As a user (and judge), I want to see exactly what went wrong when a call fails, so failures are diagnosable and never silent.

**Requirements:** Any API failure — authentication error, model-not-found, network failure, rate limit, malformed response — renders the actual error message inline on the page in the results area.

**Acceptance criteria:**
- HTTP error responses display status code plus the API's error message text (e.g., `403: API key not valid`).
- Network-level failures (fetch rejection, timeout) display a descriptive inline message.
- No failure path leaves the UI in a silent or perpetual-loading state; the loading indicator always resolves to results or an error.
- Errors render inline on the page — not only in the console, and not as a bare `alert()`.

### FR-8: Disclaimer Footer

**Requirements:** A persistent footer on the page reading exactly:

> *"Informational only — not legal advice. Generated fresh from your document, not a static database."*

**Acceptance criteria:**
- The footer is present and legible on page load and in all states (empty, loading, results, error).
- The wording matches exactly.

## 7. Data Requirements

The MVP uses **mock/sample data only** — two hardcoded documents stored as string constants in the client code. No fetching, scraping, or uploads.

| Document | Source | Required content |
|---|---|---|
| **US Bank Cash+ terms** (example 1) | Excerpted/adapted from the publicly available US Bank Cash+ Visa Signature cardmember agreement and rewards program rules | Must include the rewards **expiration/forfeiture clause** (the clause behind the $200 loss in the anchor case), plus clauses touching fees/penalties (Financial Risk), arbitration or liability limits (Rights Waived), and account closure/redemption terms (Cancellation/Refund). |
| **23andMe privacy policy** (example 2) | Excerpted/adapted from the publicly available 23andMe Privacy Statement | Must include the **third-party data sharing/sale and research-consent clauses** (the clauses behind the anchor legal action), plus data-retention terms (Data Privacy), consent/waiver language (Rights Waived), and account/data deletion terms (Cancellation/Refund). |

Constraints:

- Each document is a faithful excerpt of real public text, trimmed to roughly 3,000–8,000 characters — long enough to be credibly dense, short enough to keep API latency and token usage low for a live demo.
- Each excerpt must reliably yield flags in **at least three of the four categories** at default settings, so the personalization demo has material to work with.
- Team must verify before the demo that both excerpts produce stable, correct-looking results across repeated runs (see §10, Functionality test).

## 8. Technical Architecture

**Client-side only. No backend, no database, no build pipeline required.** A single-page web app (single HTML file with inline JS/CSS is acceptable) calling the Gemma 4 API directly.

- **API:** Google AI Studio Gemma 4 API
- **Model ID:** `gemma-4-12b-it`
- **Endpoint:** `POST https://generativelanguage.googleapis.com/v1beta/models/gemma-4-12b-it:generateContent?key={API_KEY}`
- **API key handling (demo-grade):** key held in a client-side constant or entered via an input field at runtime. Acceptable for a judged MVP demo; documented as unacceptable for production (a key proxy would be the first post-MVP change).

**Request shape:**

```json
{
  "contents": [{ "parts": [{ "text": "<dynamically constructed prompt>" }] }],
  "generationConfig": { "temperature": 0.2 }
}
```

Low temperature is required for run-to-run repeatability on the example documents (Functionality criterion, §10).

**Constructed prompt contains, in order:** fixed analysis rubric (clause identification → category assignment → severity criteria → practical-impact explanation → rights-waived summary); definitions of *only the checked categories*; literacy-level calibration instructions; required JSON output schema; the document text.

**Required model output schema** (the prompt instructs JSON only, no prose):

```json
{
  "flags": [
    {
      "category": "Financial Risk | Data Privacy | Rights Waived | Cancellation/Refund Terms",
      "clause_summary": "string — what the clause says",
      "explanation": "string — calibrated to selected literacy level",
      "why_it_matters": "string — practical consequence for the user",
      "severity": "high | moderate | minor"
    }
  ],
  "rights_you_are_giving_up": ["string — one waived right per entry, calibrated to literacy level"]
}
```

**Response handling:** extract `candidates[0].content.parts[0].text`, strip any Markdown code fences, `JSON.parse`, render. One automatic retry on parse failure; then fall back to raw-output display (FR-4).

**Error handling:** non-2xx responses surface `error.message` from the API response body inline (FR-7).

## 9. Non-Functional / Honesty Requirements

These are product requirements, not legal boilerplate. UI copy, demo script, and any in-app text must comply.

1. **No fine-tuning claims.** The product must not state or imply that the model is fine-tuned or trained on proprietary data. The system is **prompt-engineered against a fixed rubric** using an off-the-shelf Gemma 4 model, and any in-app "how it works" text must say so explicitly.
2. **No accuracy-superiority claims.** The product must not claim better accuracy than ToS;DR's human-reviewed data — this is untested. The legitimate claims are *personalization*, *literacy calibration*, and *freshness* (generated live from the provided text), which are structural differences, not accuracy claims.
3. **Informational framing only.** All risk language is framed as informational, never as legal or financial advice. The FR-8 disclaimer is mandatory; severity labels are presented as the model's assessment, not a legal determination.
4. **Honest use of prior research.** Polisis/PriBot results (88.4% classification, 82% top-3 QA) may be cited only as validation that the *approach* is sound — never presented as this product's measured accuracy.
5. **Repeatability over flash.** Temperature and prompt are tuned so example-document runs are stable; the demo must not depend on a lucky generation.
6. **Latency:** analysis should return within ~15 seconds on the example documents; the loading state makes any wait legible.
7. **Accessibility baseline:** severity conveyed by text label plus color (never color alone); form controls keyboard-operable.

## 10. Success Metrics for the Demo

Mapped explicitly to the judging criteria.

| Criterion (weight) | What the PRD commits to | Pass condition |
|---|---|---|
| **Gemma Integration (30%)** | Gemma performs the core reasoning: clause identification, category assignment, severity rating with criteria, literacy-calibrated explanation, rights-waived synthesis — all in one rubric-driven prompt. Not pass-through summarization. | Judge can inspect the console-logged prompt and see rubric + selected categories + literacy instructions; changing literacy level demonstrably changes explanation language for the same clauses. |
| **Innovation & Impact (30%)** | Live re-analysis (FR-6) is P0 and is the centerpiece demo moment: uncheck a category → re-run → those cards disappear; switch Simple↔Detailed → re-run → same clauses, different language. No listed competitor does this. | The change-settings → re-run → smoothly-replaced-results loop works on both example documents, live, without failure. |
| **Functionality (20%)** | **Explicit acceptance test:** each of the two example documents, at default settings, produces a parseable, fully rendered result — with flags in ≥3 categories and a populated rights-waived section — on **5 consecutive runs** with no parse errors or blank states. | 10/10 runs (5 per document) pass in pre-demo verification. |
| **Presentation (20%)** | The product itself communicates its differentiation: the in-product tagline *"Personalized, plain-English analysis — not a static database"* is visible in the app header, and the freshness claim is reinforced by the FR-8 footer. The pitch is legible from the product alone. | A judge seeing only the running app (no deck) can articulate the differentiation from on-screen copy plus the re-analysis demo. |

**Demo definition of done:** cold-load the page → load US Bank example → Analyze → results with the $200-style rewards-expiration clause flagged as Financial Risk → uncheck Data Privacy, switch to Simple → re-run prompt appears → Re-analyze → recalibrated, rescoped results replace the old cards → repeat with the 23andMe example showing the data-sale clause flagged → force an API error (bad key) → error message renders inline. Every step above is covered by an FR in §6.
