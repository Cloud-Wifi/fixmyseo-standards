# Changelog — FixMySEO Standards Programme

All notable changes to this standards programme are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).  
Specifications use a `v{major}.{minor}` version scheme (see GOVERNANCE.md §3).

---

## [v0.2-draft, revision 2] — 2026-11-26

Proposal. Pending ratification. Builds on the 10 October draft below.

### Why

A review of the FixMySEO reference implementation found it followed neither STANDARD.md's check list nor the SEO and AEO sub-score specifications, and that its AI-citation figures counted an engine repeating the question as a citation. This revision makes the standard describe scoring that can be implemented honestly today, and states what must be reconciled before ratification.

### Added

- **`ai-answer-measurement/v0.1` (new specification):** the measurement contract for citation rate, mention rate and share of voice. Recorded and labelled prompt corpus; evidence classes (`source_list`, `text_mention`); the echo rule; repeated sampling; denominators over measurable observations; no silent loss of failed runs; sample tiers (`exploratory` below 50 distinct questions per engine); per-engine reporting; same-rule counting for share of voice.
- **Profiles per pillar (STANDARD.md §2.4):** `profile` may be an object, e.g. `{"seo": "core", "aeo": "core", "geo": "extended"}`.
- **What each profile claims (STANDARD.md §2.4):** Core is a readiness claim, Extended an outcome claim. A Core pillar score MUST NOT be described as ranking, visibility or citation performance. Outcome measurements may accompany a Core score as evidence without altering it.
- **Site-level roll-up (STANDARD.md §6.8, proposal):** one site-level verdict per check, by a declared rule (`page_average`, `best_page`, `aggregate`, `homepage_primary`, `site_wide`, `external_lookup`); error and `noindex` pages excluded.
- **ADR Decision 17 (methodology-adr/v0.1.md):** readiness and outcomes; Core is the scored profile for all audits; `seo-scoring` and `aeo-scoring` remain the Extended methodologies; Decision 8 reconciled with the Core `aeo.faq_schema` check.

### Changed

- `audit-report.schema.json`: `profile` accepts a string or a per-pillar object.
- VALIDATOR.md rule `profile-declared`: accepts the per-pillar form; `scoring-consistent` applies per pillar.
- `geo-scoring/v0.1`: citation-rate method now points to the measurement contract; canonical URL corrected.
- `aeo-scoring/v0.1`: remaining MakeitSEO branding and `makeitseo-standards` URLs corrected (S4/S6 were not applied to this file); note added on `aeo.faq_schema` under the Core profile.

### Resolved (editor, 26 November 2026)

- **Pillar cap removed.** Both profiles score 0–100 (STANDARD.md §6.4, §6.7; front matter). Supersedes the 95/100 asymmetry of the 10 October draft. **Breaking:** a v0.1.x score rescored under v0.2 rises by a factor of 100/95.
- **Validity window** for `field` and `connected` verdicts is 30 days, not 60 (STANDARD.md §8.6, VALIDATOR.md `stale-verdict`).
- **`geo-scoring` citation-rate `scaling_factor` removed.** The sub-score is the raw rate over measurable observations.
- **Sample size.** The reference implementation's sweeps (8 to 32 questions per engine) are `exploratory` and labelled so.

### Check list reconciled (editor, 26 November 2026)

- **Added** `seo.single_h1` (Medium), `seo.og_tags` (Low), `seo.image_alt_coverage` (Low), `seo.cwv_lcp` (High), `seo.cwv_inp` (Medium), `seo.cwv_cls` (Medium), `seo.sitemap_noindex_conflict` (Low), `aeo.faq_content` (High), `aeo.question_headings` (Medium). The standard now has 28 checks.
- **Removed** `aeo.heading_hierarchy`; its `<h1>` rule is now `seo.single_h1`.
- **Changed** `aeo.direct_answer_opening`: Medium (was High); 20–80 words, no leading question word, a listed verb in the first 15 words (was 40–60 words with a definitional statement); verdicts `pass`/`fail`/`not_checked`; evidence `verb_found` replaces `contains_definition`.
- **Changed** `seo.robots_indexability`: judged on the home page; other pages may declare `noindex` and are excluded from scoring.
- **Clarified** §5.3: GEO readiness checks are evidence only when GEO is declared Extended.
- **§6.8** every check assigned a roll-up rule.
- Schema and validator updated (28 required checks at `standard`).

### Open before ratification

- Verify the arXiv and IAB references in `ai-answer-measurement/v0.1`.

---

## [v0.2-draft] — 2026-10-10

Proposal. Pending ratification. Changes listed here represent the Phase D standard refinements and are open for review.

### Added

- **D5 — Scope guardrails (STANDARD.md §1.3):** Permanent out-of-scope list added to §1.3 Non-goals. The following are non-normative and MUST NOT become conformance requirements in any version: responsiveness targets, AFR loop mechanics, label bands, display rules, scan cadences, score-change comms.
- **D3 — Conformance profiles (STANDARD.md §2.4):** New §2.4 defines Core and Extended conformance profiles. Core = twenty lab checks, `sum(earned)/sum(possible) * 95`, pillar cap 95. Extended = sub-score families, field data, weight renormalisation, cap 100. `profile` field required at `standard` and `full` levels. Resolves two-model ambiguity (see ADR Decision 16 in `methodology-adr/v0.1.md`).
- **D4 — Core/Extended cap asymmetry (STANDARD.md §6.7):** Note added clarifying that 95 (Core) and 100 (Extended) are not equivalent claims. Implementations MUST NOT present them equivalently.
- **D2 — `confidence` and `methodology_ref` (STANDARD.md §7.4):** New §7.4 makes `confidence` (`"high"` | `"low"`) and `methodology_ref` (engine-id/version string) required fields at the `full` conformance level. `methodology_ref` MUST be incremented when the scoring methodology changes materially.
- **D1 — Per-check `measured_at` (STANDARD.md §8.5):** New §8.5 requires each check entry to include `measured_at` (ISO 8601) at the `full` level, recording when that check's evidence was collected.
- **D1 — Verdict validity windows (STANDARD.md §8.6):** New §8.6 defines validity windows by measurement type: lab 90 days, field/connected 60 days. Stale verdicts MUST be disclosed. Partial-freshness audits MUST declare `confidence: "low"`.
- **D3 — ADR Decision 16 (methodology-adr/v0.1.md):** Conformance profiles rationale, alternatives considered, consequences (profile-declared, fabricated-verdict extended, Core 95/Extended 100 asymmetry, stale-verdict rules).
- **VALIDATOR.md rules 3.11–3.13:** `stale-verdict` (warning, §8.6), `methodology-ref-present` (error, §7.4), `profile-declared` (error, §2.4). Rule summary table updated to 13 rules.
- **audit-report.schema.json:** `profile`, `confidence`, `methodology_ref`, `measured_at`, `scoring.sub_scores` properties added. `standard_version` extended to enum `["0.1", "0.2-draft"]`. Score maximums updated to 100 for Extended profile compatibility.

### Resolved

- **OD3 — freshness floor:** 0.30 (spec value wins; supersedes ADR #9 which stated 0.40).

### Breaking changes

- `profile` field required at `standard` and `full` conformance levels. Existing v0.1.x audits lacking `profile` will fail the `profile-declared` validator rule.

### Migration guide

Add `"profile": "core"` to any existing audit report produced by an implementation using only the §6.4 formula. Implementations using sub-score families with weight renormalisation declare `"profile": "extended"`.

---

## [v0.1.2] — 2026-09-09

Spec erratum. No weight values, measurement procedures, or verdict definitions changed.

### Fixed

- **S1 — weight-sum annotation (seo-scoring/v0.1):** Non-local sub-score weights (0.30 + 0.25 + 0.22 + 0.10 + 0.08 + 0.03) sum to 0.98, not 1.00. The Total row in the weight table now reads "98% (nominal) — see Aggregation note for renormalisation".
- **S7 — missing renormalisation rule (seo-scoring/v0.1):** Added "Aggregation note — renormalisation when sub-scores are absent" section specifying that null sub-scores are excluded from aggregation and the pillar score is computed as `sum(weight_i × score_i for non-null) / sum(weight_i for non-null)`. Assigning a non-null default to an unmeasured sub-score is a fabricated verdict under STANDARD.md §3.1.
- **S6 — legacy MakeitSEO branding (seo-scoring/v0.1):** Fixed "MakeitSEO Standards Programme" references in Contributing section, footer, and references. Corrected repo URL from `makeitseo-standards` to `fixmyseo-standards`.
- **S3 — broken README links:** Fixed two links that pointed to a non-existent `fixmyseo-standard/` subdirectory. Corrected to `STANDARD.md` and `VALIDATOR.md` at the repository root.
- **S4 — wrong repository org/slug in STANDARD.md and VALIDATOR.md:** All URLs used the stale `cloud-wifi/fixmyseo-standard` path. Corrected to `Cloud-Wifi/fixmyseo-standards` throughout both files (4 occurrences each).

### Noted (pending decision)

- **S2 — freshness floor conflict (content-freshness/v0.1):** This document specifies a floor of 0.30; CHANGELOG v0.1 and ADR #9 state 0.40. A conflict note has been added to the "Freshness multiplier" definition. The value will be corrected once OD3 is resolved; no implementation change is made at this patch.

### Already resolved (no change required)

- **S5:** Package references already use `@fixmyseo/standard`.

---

## [v0.1.1] — 2026-05-20

Documentation updates.

---

## [v0.1] — 2026-05-12

### Initial publication of the FixMySEO Standards Programme

This release publishes the first set of normative specifications for measuring website visibility across traditional search, answer engines, and AI-generated responses.

#### Specifications published

| Specification | Path | Summary |
|---------------|------|---------|
| FixMySEO Standard | `STANDARD.md` | Three-pillar framework (SEO / AEO / GEO) with overall score = arithmetic mean |
| SEO Scoring | `seo-scoring/v0.1.md` | 6 sub-scores: content quality (30%), technical health (25%), authority signals (22%), content freshness (10%), runtime compatibility (8%), brand mentions (3%) |
| AEO Scoring | `aeo-scoring/v0.1.md` | 5 sub-scores: AIO presence (40%), featured snippet (25%), knowledge panel (15%), PAA (10%), runtime compatibility (10%) |
| GEO Scoring | `geo-scoring/v0.1.md` | 8 sub-scores: citation rate (20%), brand mentions (15%), mention share (10%), content freshness (10%), platform affinity (10%), structured content (10%), AI crawler (10%), runtime compatibility (15%) |
| Methodology ADR | `methodology-adr/v0.1.md` | 15 Architectural Decision Records covering pillar design, scoring formulae, and measurement protocols |
| Methodology Overview | `methodology-overview/v0.1.md` | Readable guide to all three pillars + Retrievability derived view |
| Agent Runtime Compatibility | `agent-runtime-compatibility/v0.1.md` | ARC protocol — machine-readable runtime capability declarations |
| AI Crawler Accessibility | `ai-crawler-accessibility/v0.1.md` | robots.txt, sitemap, structured-data crawlability signals |
| Brand Web Mentions | `brand-web-mentions/v0.1.md` | Off-domain brand mention measurement (weighted mention score) |
| Cascade Monitoring | `cascade-monitoring/v0.1.md` | Event-based threshold anomaly detection |
| Content Freshness | `content-freshness/v0.1.md` | Per-page freshness multiplier (0.4–1.0) derivation |
| Local SEO Signals | `local-seo-signals/v0.1.md` | GBP/NAP completeness (v0.2 active measurement milestone) |
| Per-Platform Source Affinity | `per-platform-source-affinity/v0.1.md` | Platform-level citation affinity score |
| Structured Content Density | Not yet published | Schema type coverage × field completeness × multi-schema diversity |

#### Structural artefacts published

- `audit-report.schema.json` — JSON Schema for conformant audit output
- `STANDARD.md` — human-readable overview of the FixMySEO Standard
- `VALIDATOR.md` — documentation for the `@fixmyseo/standard` CLI validator
- `README.md` — programme introduction and quick-start
- `CONTRIBUTING.md` — contribution guide (editor-led model at v0.1)
- `CODE_OF_CONDUCT.md` — Contributor Covenant 2.1
- `GOVERNANCE.md` — governance model, versioning policy, Stage 2 transition path
- `CHANGELOG.md` — this file

#### Key architectural decisions (from methodology-adr/v0.1)

| Decision | ADR | Summary |
|----------|-----|---------|
| Three outcome pillars only (no composite pillar) | #1 | SEO / AEO / GEO; no "AI visibility" meta-pillar |
| Overall = arithmetic mean | #6 | (SEO + AEO + GEO) / 3; no pillar weighting |
| FAQ/HowTo schema removed from AEO | #2 | Schema annotation ≠ answer-engine surface; moved to SEO content proxy |
| ARC findings route to pillars | #3 | Per `relevant_outcome_pillar` with even distribution for multi-pillar runtimes |
| Retrievability = derived view | #15 | (agent_runtime_readiness + geo_ai_crawler) / 2; NOT a fourth pillar |
| Freshness multiplier approach | #9 | Multiplier-as-modifier (0.4–1.0) over freshness as an additive signal |

#### Reference implementation

The FixMySEO audit engine at [fixmyseo.com](https://fixmyseo.com) is the designated reference implementation of this standard as of v0.1.

---

## Notes on pre-v1.0 versioning

- Versions `v0.x` are pre-stable. Normative text may change between minor versions.
- Implementations conformant with `v0.1` should be re-validated when `v0.2` is published.
- `v1.0` marks the first stable release; breaking changes from that point require TAB approval and 90 days notice.
