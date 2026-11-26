---
version: "0.2-draft"
name: AI Visibility Audit Standard
description: >
  Open specification for producing conformant audits of AI search
  visibility across traditional search engines and generative AI platforms.
license: CC-BY-4.0
published: 2026-04-23
editor: Cloud WiFi Limited
repository: https://github.com/Cloud-Wifi/fixmyseo-standards
canonical_url: https://github.com/Cloud-Wifi/fixmyseo-standards/blob/main/STANDARD.md

pillars:
  seo:
    name: Search Engine Optimisation
    description: Technical discoverability by traditional search engine crawlers.
  aeo:
    name: Answer Engine Optimisation
    description: Content structure for direct-answer retrieval and featured-snippet eligibility.
  geo:
    name: Generative Engine Optimisation
    description: Citation and reference by large-language-model-based search platforms.

scoring:
  impact_bands:
    high: 20
    medium: 10
    low: 5
  verdict_points:
    pass: 1.0
    warning: 0.5
    fail: 0.0
    not_checked: excluded
  pillar_formula: "sum(earned) / sum(possible) * 100"
  overall_formula: "mean(pillar_scores)"
  pillar_cap: 100
  rounding: "round-half-up to nearest integer"

checks:

  seo.https:
    pillar: seo
    measurement_type: lab
    action_category: auto_deployable
    impact: high
    detection: http_probe
    verdicts: [pass, fail, not_checked]
    evidence_required: [final_url, final_protocol]
    description: >
      The audited URL, after following redirects, MUST be served over HTTPS.

  seo.mobile_viewport:
    pillar: seo
    measurement_type: lab
    action_category: auto_deployable
    impact: medium
    detection: html_meta_tag
    verdicts: [pass, fail, not_checked]
    evidence_required: [viewport_value]
    description: >
      A <meta name="viewport"> element MUST be present in the document head
      with a content value that includes "width=device-width".

  seo.title_tag:
    pillar: seo
    measurement_type: lab
    action_category: auto_deployable
    impact: high
    detection: html_element
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [title_text, title_length]
    description: >
      A non-empty <title> element MUST be present. Length SHOULD be between
      10 and 70 characters inclusive.

  seo.meta_description:
    pillar: seo
    measurement_type: lab
    action_category: auto_deployable
    impact: medium
    detection: html_meta_tag
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [description_text, description_length]
    description: >
      A <meta name="description"> element SHOULD be present. Length SHOULD
      be between 50 and 160 characters inclusive.

  seo.canonical_url:
    pillar: seo
    measurement_type: lab
    action_category: auto_deployable
    impact: medium
    detection: html_link_tag
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [canonical_href, resolves_to_self]
    description: >
      A <link rel="canonical"> element SHOULD be present. Its href SHOULD
      resolve to the audited URL after normalisation.

  seo.robots_indexability:
    pillar: seo
    measurement_type: lab
    action_category: auto_deployable
    impact: high
    detection: composite
    verdicts: [pass, fail, not_checked]
    evidence_required: [robots_txt_disallows, meta_robots_directives, x_robots_tag]
    description: >
      The home page MUST NOT be blocked from indexing by any of the three
      robots signals: robots.txt Disallow, <meta name="robots"> noindex,
      or X-Robots-Tag header noindex. Other pages may declare noindex; they
      are then excluded from scoring (§6.8).

  seo.sitemap_present:
    pillar: seo
    measurement_type: lab
    action_category: auto_deployable
    impact: low
    detection: http_probe
    verdicts: [pass, fail, not_checked]
    evidence_required: [sitemap_url, sitemap_reachable, sitemap_valid_xml]
    description: >
      An XML sitemap SHOULD be reachable at /sitemap.xml or declared in
      robots.txt via a "Sitemap:" directive.

  seo.review_signals:
    pillar: seo
    measurement_type: connected
    action_category: advisory
    local_intent_only: true
    impact: high
    detection: gbp_api
    verdicts: [pass, warning, fail, not_checked]
    evidence_required:
      - review_count
      - review_velocity_30d
      - average_rating
      - rating_trend_90d
      - response_rate
      - response_time_hours
    description: >
      For local-intent businesses, Google Business Profile review health is
      a primary signal for AI assistant citation. Review count SHOULD exceed
      the category median. Review velocity SHOULD be positive over the
      trailing 30 days. Average rating SHOULD be 4.0 or above. Owner response
      rate SHOULD exceed 80%. This check is advisory: the conformant
      implementation measures and reports but cannot solicit or post reviews
      on the operator's behalf.

  seo.single_h1:
    pillar: seo
    measurement_type: lab
    action_category: draft_handoff
    impact: medium
    detection: dom_structure
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [h1_count]
    description: >
      The document SHOULD contain exactly one <h1>. Fail for none; warning
      for more than one.

  seo.og_tags:
    pillar: seo
    measurement_type: lab
    action_category: auto_deployable
    impact: low
    detection: html_meta_tag
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [og_title_present, og_description_present, og_image_present]
    description: >
      Open Graph og:title, og:description and og:image SHOULD be present
      with non-empty content. Warning when one or two are present.

  seo.image_alt_coverage:
    pillar: seo
    measurement_type: lab
    action_category: draft_handoff
    impact: low
    detection: dom_structure
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [images_total, images_with_alt]
    description: >
      At least 80% of <img> elements SHOULD carry a non-empty alt attribute.
      Warning from 60% to under 80%; fail under 60%. A page with no images
      passes.

  seo.cwv_lcp:
    pillar: seo
    measurement_type: lab
    action_category: advisory
    impact: high
    detection: external_lookup
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [metric_value, data_source]
    description: >
      Largest Contentful Paint SHOULD be 2.5 s or less (pass); up to 4.0 s
      is a warning; above 4.0 s fails. not_checked when no measurement is
      available.

  seo.cwv_inp:
    pillar: seo
    measurement_type: lab
    action_category: advisory
    impact: medium
    detection: external_lookup
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [metric_value, data_source]
    description: >
      Interaction to Next Paint SHOULD be 200 ms or less (pass); up to
      500 ms is a warning; above 500 ms fails. not_checked when no
      measurement is available.

  seo.cwv_cls:
    pillar: seo
    measurement_type: lab
    action_category: advisory
    impact: medium
    detection: external_lookup
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [metric_value, data_source]
    description: >
      Cumulative Layout Shift SHOULD be 0.1 or less (pass); up to 0.25 is a
      warning; above 0.25 fails. not_checked when no measurement is
      available.

  seo.sitemap_noindex_conflict:
    pillar: seo
    measurement_type: lab
    action_category: advisory
    impact: low
    detection: composite
    verdicts: [pass, warning, not_checked]
    evidence_required: [conflicting_urls]
    description: >
      A sitemap SHOULD NOT list URLs that declare noindex. Warning when it
      does; this check never fails.

  aeo.faq_schema:
    pillar: aeo
    measurement_type: lab
    action_category: auto_deployable
    impact: medium
    detection: jsonld_parse
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [schema_found, question_count]
    description: >
      FAQPage schema (schema.org) SHOULD be present on pages whose content
      is structured as question-answer pairs. Warning is emitted when FAQ
      content is detected heuristically but no schema is attached.

  aeo.direct_answer_opening:
    pillar: aeo
    measurement_type: lab
    action_category: draft_handoff
    impact: medium
    detection: content_analysis
    verdicts: [pass, fail, not_checked]
    evidence_required: [first_paragraph_text, word_count, verb_found]
    description: >
      The home page's opening paragraph SHOULD be 20 to 80 words, SHOULD NOT
      start with a question word, and SHOULD contain a clear verb (is, are,
      has, offers, provides, helps, makes, builds, delivers, ...) in its
      first 15 words.

  aeo.article_schema:
    pillar: aeo
    measurement_type: lab
    action_category: auto_deployable
    impact: medium
    detection: jsonld_parse
    verdicts: [pass, fail, not_checked]
    evidence_required: [schema_found, required_properties_present]
    description: >
      Pages whose primary content type is editorial (article, blog post,
      news item) SHOULD declare Article, NewsArticle, or BlogPosting
      schema with at least headline, author, and datePublished.

  aeo.organization_schema:
    pillar: aeo
    measurement_type: lab
    action_category: auto_deployable
    impact: low
    detection: jsonld_parse
    verdicts: [pass, fail, not_checked]
    evidence_required: [schema_found, has_name, has_url]
    description: >
      Organization or LocalBusiness schema SHOULD be present somewhere
      on the site (typically the homepage) with at least name and url.

  aeo.faq_content:
    pillar: aeo
    measurement_type: lab
    action_category: draft_handoff
    impact: high
    detection: content_analysis
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [pair_count]
    description: >
      The site SHOULD have visible question-and-answer content. The count is
      the higher of the page's visible question-answer pairs and the
      questions declared in its FAQPage schema: 8 or more passes, 3 to 7 is
      a warning, fewer than 3 fails.

  aeo.question_headings:
    pillar: aeo
    measurement_type: lab
    action_category: draft_handoff
    impact: medium
    detection: dom_structure
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [question_heading_count]
    description: >
      <h2>, <h3> or <h4> headings phrased as questions (starting with a
      question word or ending in "?"). Counted across the site: 3 or more
      passes, 1 or 2 is a warning, none fails.

  geo.llms_txt_present:
    pillar: geo
    measurement_type: lab
    action_category: auto_deployable
    impact: medium
    detection: http_probe
    verdicts: [pass, fail, not_checked]
    evidence_required: [llms_txt_reachable, llms_txt_valid]
    description: >
      An llms.txt file MAY be reachable at the site root. Presence is
      rewarded; absence is not penalised as fail, but reported as the
      relevant not_checked distinction requires deliberate author action.

  geo.sameas_authority:
    pillar: geo
    measurement_type: lab
    action_category: auto_deployable
    impact: high
    detection: jsonld_parse
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [sameas_count, authoritative_domains]
    description: >
      Organization or Person schema SHOULD include a sameAs array
      referencing at least two authoritative external domains from the
      informative reference list (Wikidata, Wikipedia, Crunchbase, LinkedIn,
      Companies House, verified social profiles).

  geo.directory_presence:
    pillar: geo
    measurement_type: lab
    action_category: advisory
    impact: medium
    detection: external_lookup
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [directory_sources_checked, listings_found, sources_timestamp]
    description: >
      The audited entity SHOULD be findable in at least one authoritative
      structured directory (Wikidata, Crunchbase, OpenCorporates, or
      equivalent jurisdictional registry). Each directory source MUST
      declare the lookup timestamp.

  geo.about_page_depth:
    pillar: geo
    measurement_type: lab
    action_category: draft_handoff
    impact: low
    detection: content_analysis
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [about_page_url, word_count, entity_markers]
    description: >
      An identifiable About page SHOULD exist and SHOULD contain at least
      300 words of substantive entity-describing content (who, what, where,
      when, founding, purpose).

  geo.entity_consistency:
    pillar: geo
    measurement_type: lab
    action_category: auto_deployable
    impact: medium
    detection: cross_page
    verdicts: [pass, warning, fail, not_checked]
    evidence_required: [canonical_entity_name, name_variants, address_variants]
    description: >
      The primary entity name and primary address SHOULD be consistent
      across schema markup, visible copy, and any declared directory
      listings. Warning is emitted for minor variants (punctuation,
      abbreviation); fail is emitted for material divergence.

  geo.review_platform_presence:
    pillar: geo
    measurement_type: field
    action_category: advisory
    impact: medium
    detection: external_lookup
    verdicts: [pass, warning, fail, not_checked]
    evidence_required:
      - platforms_checked
      - platforms_present
      - platforms_missing
    description: >
      Presence on industry-relevant third-party review platforms (Yelp,
      TripAdvisor, Trustpilot, G2, Capterra, or sector-specific equivalents)
      reinforces AI citation confidence. The conformant implementation checks
      for entity presence on declared platforms and reports where the
      business is missing. This check is advisory: the conformant
      implementation cannot create listings on behalf of the operator.

  geo.inbound_citation_velocity:
    pillar: geo
    measurement_type: field
    action_category: advisory
    impact: medium
    detection: external_lookup
    verdicts: [pass, warning, fail, not_checked]
    evidence_required:
      - citation_count_current
      - citation_count_prior_period
      - velocity_direction
      - top_citing_domains
    description: >
      Growing inbound citation volume from authoritative third-party domains
      is a leading indicator of AI citation inclusion. This check is
      advisory: the conformant implementation measures and trends citation
      velocity but cannot generate off-site citations on behalf of the
      operator.

conformance_levels:
  minimal:
    description: One check, one valid verdict.
    required:
      - standard_version
      - audited_url
      - timestamp
      - checks
  standard:
    description: All 20 launch checks present with valid verdicts.
    required:
      - standard_version
      - audited_url
      - timestamp
      - checks.seo.https
      - checks.seo.mobile_viewport
      - checks.seo.title_tag
      - checks.seo.meta_description
      - checks.seo.canonical_url
      - checks.seo.robots_indexability
      - checks.seo.sitemap_present
      - checks.seo.review_signals
      - checks.seo.single_h1
      - checks.seo.og_tags
      - checks.seo.image_alt_coverage
      - checks.seo.cwv_lcp
      - checks.seo.cwv_inp
      - checks.seo.cwv_cls
      - checks.seo.sitemap_noindex_conflict
      - checks.aeo.faq_schema
      - checks.aeo.direct_answer_opening
      - checks.aeo.article_schema
      - checks.aeo.organization_schema
      - checks.aeo.faq_content
      - checks.aeo.question_headings
      - checks.geo.llms_txt_present
      - checks.geo.sameas_authority
      - checks.geo.directory_presence
      - checks.geo.about_page_depth
      - checks.geo.entity_consistency
      - checks.geo.review_platform_presence
      - checks.geo.inbound_citation_velocity
  full:
    description: Standard plus complete evidence, scoring, methodology metadata, and source attribution.
    required:
      - standard_version
      - audited_url
      - timestamp
      - checks.*
      - checks.*.evidence
      - scoring.pillar_scores
      - scoring.overall_score
      - scoring.overall_score_semantics
      - methodology.engine_version
      - methodology.data_sources
---

# AI Visibility Audit Standard v0.1

**An Open Specification for Measuring Visibility Across Search Engines and Generative AI Platforms**

Cloud WiFi Limited · Published 23 April 2026 · Licensed under CC-BY 4.0

---

## 1. Introduction

### 1.1 Purpose

This document specifies an open, implementable standard for measuring the visibility of a web property across three retrieval surfaces: traditional search engines, answer-engine features (featured snippets, direct answers, People-Also-Ask), and generative AI platforms. It defines a fixed set of conformance checks, a scoring methodology, and a report format that any tool may implement to produce comparable, reproducible audits.

The standard exists because the current state of AI visibility measurement is marketing. Commercial tools publish scores without disclosing what is measured, how it is measured, or whether the results are reproducible. The AI Visibility Audit Standard is an attempt to replace claims with conformance.

### 1.2 Scope

This standard covers:

- The machine-readable structure of a conformant audit report.
- Twenty named checks grouped into three pillars — SEO, AEO, and GEO.
- The detection methods, verdict rules, and evidence requirements for each check.
- A scoring methodology that converts verdicts into per-pillar and overall scores.
- Three conformance levels: minimal, standard, and full.
- Versioning, deprecation, and change-control policy.

### 1.3 Non-goals

This standard does not:

- Prescribe the content strategy, editorial approach, or commercial positioning of audited sites.
- Rank the relative importance of the three pillars beyond the impact bands on individual checks.
- Define a methodology for directly querying generative AI platforms to measure citation rates. That measurement is valuable but depends on unstable third-party APIs and is deferred to a future version.
- Supersede existing web standards. It references W3C, WHATWG, IETF, and schema.org specifications; it does not replace them.

The following concerns are permanently out of the normative scope of this standard. They are implementation decisions and MUST NOT be encoded as conformance requirements in any version of this document:

- **Responsiveness targets.** How quickly an implementation must detect a change and re-audit.
- **AFR loop mechanics.** The Automated Fix & Retry cycle — when fixes are deployed, how deployment is verified, and when a follow-up audit is triggered.
- **Label bands.** The mapping of numeric scores to qualitative labels (e.g., "Good", "Needs Work", "Critical"). Label vocabulary and band boundaries are implementation-defined.
- **Display rules.** How implementations render scores, badges, sub-score breakdowns, or confidence indicators to end users.
- **Scan cadences.** The frequency at which implementations re-audit a domain.
- **Score-change communications.** What notifications or messages an implementation sends when an audit score changes.

### 1.4 Relationship to other standards

This standard builds on and references, without modifying, the following:

- RFC 2119 and RFC 8174 for normative terminology.
- IETF RFC 9309 for robots.txt semantics.
- WHATWG HTML for document structure.
- schema.org for structured-data vocabularies.
- Google Search Central documentation for indexability signals.

Where the prose of this standard and any of the above diverge, the external standard governs for its own domain, and a clarifying note is added to this standard's change log.

---

## 2. Definitions and conformance

### 2.1 Normative terminology

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, MAY, and OPTIONAL in this document are to be interpreted as described in BCP 14 (RFC 2119 and RFC 8174) when, and only when, they appear in all capitals.

### 2.2 Glossary

**Action category.** The default actionability of a check's finding for the reference implementation. One of `auto_deployable` (the implementation detects, deploys the fix, and verifies without customer intervention), `draft_handoff` (the implementation detects and drafts the fix; the customer reviews and publishes), or `advisory` (the implementation detects and quantifies the problem; the customer must act externally to resolve it). This field is informative, not normative. Implementations MAY override at the finding level if runtime conditions change the category.

**Audit report.** A structured document, conformant to this standard, describing the outcome of running the defined checks against a single URL at a single point in time.

**Check.** A named, versioned unit of measurement defined in the front matter of this standard under the `checks` key. Each check produces a single verdict for a single URL.

**Conformance level.** One of three tiers — minimal, standard, full — that an audit report may claim. Each level defines a set of required fields.

**Detection method.** The category of technical operation used to evaluate a check. Enumerated values: `http_probe`, `html_meta_tag`, `html_link_tag`, `html_element`, `dom_structure`, `jsonld_parse`, `content_analysis`, `composite`, `cross_page`, `external_lookup`.

**Evidence.** The raw observations recorded by the implementation that support a verdict. Each check declares the evidence fields required at the `full` conformance level.

**Impact band.** The weight applied to a check when computing scores. One of `high` (20 points), `medium` (10 points), or `low` (5 points).

**Measurement type.** The category of observation a check produces. One of `lab` (synthetic, reproducible, derived from a single crawl or a single API call to a declared source), `field` (aggregated from real-world signals or external lookups; no customer account required), or `connected` (measurement requires customer OAuth or API key connection to a third-party service; cannot be performed in unauthenticated mode). Conformant implementations MUST return `not_checked` for `connected` checks when operating in unauthenticated mode. See also Appendix C.8.

**Implementation.** A software tool that produces audit reports conformant to this standard.

**Pillar.** One of three fixed groupings — SEO, AEO, GEO — to which every check belongs. Pillars are enumerated in the front matter and are fixed within a version.

**Reference implementation.** The singular implementation designated as canonical by this standard. The reference implementation's behaviour is authoritative where the prose of this standard is ambiguous.

**Verdict.** The outcome of a single check for a single URL. One of `pass`, `warning`, `fail`, `not_checked`. The verdict set per check is declared in the front matter.

### 2.3 Conformance levels

An audit report that claims conformance MUST declare its level. The three levels are:

**Minimal.** The audit report parses against the JSON Schema, contains `standard_version`, `audited_url`, `timestamp`, and at least one valid check entry with a valid verdict.

**Standard.** All twenty-eight checks are present. Each check contains a valid verdict from its declared verdict set. The four `minimal`-level fields are present.

**Full.** The `standard` level, plus: every check contains the evidence fields declared as `evidence_required`; scoring is present and reproducible from the verdicts using the formulas defined in this document; methodology metadata (engine version, data sources, timestamps per external lookup) is present and complete.

An implementation MAY submit audits at any level. An implementation claiming `full` conformance MUST produce audits that reconcile against the validator with zero errors at the `full` level.

### 2.4 Conformance profiles

This standard defines two **conformance profiles** that describe distinct scoring models. A conformant audit report MUST declare its profile. The `profile` field is required at the `standard` and `full` conformance levels.

#### Core profile

The Core profile corresponds to the formula defined in §6.4 and §6.5: the checks defined in this document, scored as `sum(earned) / sum(possible) * 100` per pillar, on a 0–100 scale.

- The Core profile is suitable for any conformant implementation operating solely from a page crawl.
- Sub-score breakdowns, field-data enrichment, and weighted renormalization are not applicable within the Core profile.
- A Core-profile pillar in which every scored check passes scores 100. That is a statement about the checks, not about the site: see "What each profile claims" below.

#### Extended profile

The Extended profile supplements the Core checks with a sub-score family, field-data inputs, and weight renormalization (B2: exclusion of null sub-scores from the weighted denominator). Extended pillars are scored 0–100.

- The Extended profile is an additive layer. It MUST include all Core checks and MUST NOT contradict Core check verdicts.
- Sub-scores are defined by the implementing engine and MUST be included in audit output as `scoring.sub_scores`.
- Field-data sub-scores (those derived from external lookups rather than synthetic crawl) MUST carry `measurement_type: field` in their sub-score metadata.
- Weight renormalization under Extended: sub-scores with null input data are excluded from both the numerator and denominator of the weighted average (see §6.4 for the Core formula; the Extended formula substitutes active sub-score weight sums).
- Both profiles score 0–100. An Extended-profile score reflects a different measurement model, not a relaxed or a stricter standard.
- A fabricated Extended-profile score — one that claims Extended scoring without providing the required sub-score data — is a conformance violation.

#### Profile declaration

The `profile` field MUST appear at the top level of the audit report alongside `standard_version`. Validator rule `profile-declared` (VALIDATOR.md §3.13) enforces this requirement. It takes one of two forms:

- a single string, `"core"` or `"extended"`, when every pillar is scored under the same profile; or
- an object naming the profile of each pillar, when they differ:

```json
"profile": { "seo": "core", "aeo": "core", "geo": "extended" }
```

Profiles are declared **per pillar** because the evidence available differs per pillar. An implementation can verify a site's on-page checks from a crawl today, while having measured AI answers for the same site and no ranking or backlink data at all. Declaring one profile for the whole report would force it either to understate what it measured or to overstate it. A pillar declared `"extended"` MUST meet every Extended requirement above for that pillar; a pillar declared `"core"` MUST be scored by §6.4 alone.

#### What each profile claims

The two profiles answer different questions, and a report MUST NOT present one as the other.

- A **Core** pillar score is a **readiness** claim: the site passes the checks that make it readable, indexable and quotable. It is computed from the site itself, is reproducible by any party, and moves when the site is changed. It says nothing about whether the site ranks, is shown in an answer surface, or is cited. A new site with no visitors can hold a high Core score honestly.
- An **Extended** pillar score is an **outcome** claim: it includes measurements of what search engines and AI engines actually do with the site. It depends on third-party systems, moves slowly, and is noisier than a readiness score.

An implementation MUST NOT describe a Core pillar score as a measure of ranking, visibility, answer-surface presence or citation performance, in the report or in any presentation of it. (This constrains what is claimed, not how it is displayed: label vocabulary and layout remain out of scope under §1.3.)

Outcome measurements that are not part of a declared Extended pillar MAY be included in a report as evidence alongside a Core score. They MUST then be reported as measurements, with their own `methodology_ref`, and MUST NOT alter the Core pillar score.

Measurements of AI engine answers (citation rate, mention rate, share of voice) are outcome measurements and MUST follow `ai-answer-measurement/v0.1` wherever they appear.

---

## 3. Measurement principles

### 3.1 Honest measurement

Every check in this standard is directly observable. A verdict MUST be derived from an actual observation of the audited URL (or, for `external_lookup` checks, the declared external source). Inferring a verdict from a proxy signal — for example, asserting that a page is cited by ChatGPT because the page contains FAQ schema — is prohibited. Proxy inference is the single most common failure mode of commercial AI-visibility tools, and this standard exists in part to make it mechanically refutable.

### 3.2 Source transparency

Every check whose verdict depends on an external data source MUST declare the source in its evidence block. For `external_lookup` checks, the source name, the lookup timestamp, and the matched identifier (if any) are required at the `full` conformance level.

### 3.3 Verdict semantics

Verdicts are defined as follows, and implementations MUST apply these definitions consistently:

- `pass` — the observation meets the check's criteria as defined in its `description`.
- `warning` — the observation meets the check's criteria in part, or meets them with a qualification that is material enough to report but not severe enough to fail.
- `fail` — the observation does not meet the check's criteria.
- `not_checked` — the implementation did not evaluate the check. The verdict MUST NOT be `not_checked` when the check was evaluated and returned no result; in that case, the verdict is `fail`.

The distinction between `fail` and `not_checked` is load-bearing. A check that was evaluated and produced no qualifying observation is `fail`. A check that was not evaluated — because the implementation does not support it, because the data source was unreachable, because the audited URL returned a non-200 response — is `not_checked`. Mixing these two states breaks score comparability across implementations.

### 3.4 Graceful-unknown handling

An implementation that encounters a check it does not recognise MUST preserve the check in the output and exclude it from scoring. An implementation that encounters an unknown verdict value for a known check MUST treat the verdict as `not_checked` and emit a warning. An implementation that encounters an unknown pillar MUST reject the audit report as malformed.

These rules are defined more fully in §8 and are cross-referenced from the JSON Schema exported alongside this document.

---

## 4. The three pillars

### 4.1 SEO — Search Engine Optimisation

The SEO pillar measures technical discoverability by traditional search-engine crawlers. It is the oldest and most settled of the three pillars, and its checks reflect stable, documented behaviours of major search engines. The SEO pillar is not sufficient for AI visibility on its own, but failure at the SEO pillar generally implies failure at the other two, because AI platforms typically ingest web content via crawling pipelines that share characteristics with search-engine crawlers.

### 4.2 AEO — Answer Engine Optimisation

The AEO pillar measures content structure for direct-answer retrieval. It covers the features that determine whether a page is eligible to appear as a featured snippet, a People-Also-Ask expansion, or an AI Overview extract. The AEO pillar is the bridge between SEO and GEO: the same structural signals that help a page win a featured snippet also help it be cited by a generative AI platform. Most AEO checks are content-structure checks (headings, direct-answer openings, question-answer schema) rather than technical-discoverability checks.

### 4.3 GEO — Generative Engine Optimisation

The GEO pillar measures citation-friendliness for generative AI platforms. Its checks reflect the features that correlate with being referenced or cited by ChatGPT, Perplexity, Claude, and other LLM-based search surfaces. The GEO pillar is the newest and least settled. This version of the standard deliberately limits GEO checks to verifiable, entity-authority signals (directory presence, sameAs authority, About-page depth, entity consistency) and excludes direct citation-rate measurement, because the latter depends on platform APIs that are unstable and not universally available.

### 4.4 How the pillars relate

A site that passes every SEO check but fails every AEO and GEO check is technically findable but structurally invisible to AI platforms. A site that passes every AEO and GEO check but fails SEO is unreachable. The three pillars are interdependent, and a well-optimised site scores comparably across all three.

The standard does not apply a weighting between pillars when computing the overall score. Each pillar score is computed independently and the overall score is the mean. This is deliberate: the relative importance of the three pillars will change over time as AI platforms evolve, and encoding a static weighting would embed a time-limited opinion into the standard.

---

## 5. Check specifications

This section is normative. Each check defines a detection method, a verdict rule, an evidence requirement, an impact band, and at least one informative reference.

### 5.1 SEO checks

#### 5.1.1 seo.https

**Detection.** HTTP probe. The implementation issues a GET request to the audited URL, follows redirects up to a reasonable limit (RECOMMENDED: 10), and observes the final URL.

**Verdict rules.**
- `pass` — the final URL scheme is `https:`.
- `fail` — the final URL scheme is `http:`, or the request failed with a scheme-related error (e.g., mixed-content blocking).
- `not_checked` — the implementation was unable to issue the request for non-scheme reasons (DNS failure, timeout).

**Evidence required at full level.**
- `final_url` — the URL after redirect resolution.
- `final_protocol` — `http` or `https`.

**Impact.** High.

**Action category.** auto_deployable.

**Informative references.** RFC 9110 §4.2.2; MDN Web Docs, "HTTPS"; Google Search Central, "Secure your site with HTTPS".

---

#### 5.1.2 seo.mobile_viewport

**Detection.** HTML meta tag. The implementation parses the audited document and inspects `<meta name="viewport">` in the `<head>`.

**Verdict rules.**
- `pass` — a viewport meta tag is present and its `content` attribute contains `width=device-width` (case-insensitive).
- `fail` — no viewport meta tag present, or present but missing `width=device-width`.
- `not_checked` — the document could not be parsed as HTML.

**Evidence required at full level.**
- `viewport_value` — the full content attribute of the viewport tag, or `null` if absent.

**Impact.** Medium.

**Action category.** auto_deployable.

**Informative references.** W3C, "CSS Device Adaptation"; Google Search Central, "Mobile-friendly test".

---

#### 5.1.3 seo.title_tag

**Detection.** HTML element. The implementation parses the audited document and inspects the `<title>` element in the `<head>`.

**Verdict rules.**
- `pass` — a single non-empty `<title>` is present whose text length is between 10 and 70 characters inclusive, after whitespace normalisation.
- `warning` — a non-empty `<title>` is present but its length is outside the 10–70 character band.
- `fail` — no `<title>` present, or `<title>` is empty after whitespace normalisation, or multiple `<title>` elements are present.
- `not_checked` — the document could not be parsed as HTML.

**Evidence required at full level.**
- `title_text` — the normalised title text.
- `title_length` — integer character count after normalisation.

**Impact.** High.

**Action category.** auto_deployable.

**Informative references.** WHATWG HTML §4.2.2; Google Search Central, "Influencing your title links in search".

---

#### 5.1.4 seo.meta_description

**Detection.** HTML meta tag.

**Verdict rules.**
- `pass` — a `<meta name="description">` is present whose `content` length is between 50 and 160 characters inclusive.
- `warning` — meta description is present but outside the 50–160 character band.
- `fail` — no meta description present.
- `not_checked` — the document could not be parsed as HTML.

**Evidence required at full level.**
- `description_text` — the description content.
- `description_length` — integer character count.

**Impact.** Medium.

**Action category.** auto_deployable.

**Informative references.** Google Search Central, "Meta descriptions".

---

#### 5.1.5 seo.canonical_url

**Detection.** HTML link tag.

**Verdict rules.**
- `pass` — a `<link rel="canonical">` is present and its `href`, after URL normalisation, equals the audited URL.
- `warning` — a canonical link is present but resolves to a different URL than the audited one. This is a legitimate configuration (e.g., deliberate self-canonical to a cleaned variant) but warrants review.
- `fail` — no canonical link present.
- `not_checked` — the document could not be parsed as HTML.

**Evidence required at full level.**
- `canonical_href` — the raw href attribute value.
- `resolves_to_self` — boolean.

**Impact.** Medium.

**Action category.** auto_deployable.

**Informative references.** Google Search Central, "Consolidate duplicate URLs"; RFC 6596.

---

#### 5.1.6 seo.robots_indexability

**Detection.** Composite. The implementation inspects three signals in order: robots.txt at the site root, `<meta name="robots">` in the document, and the `X-Robots-Tag` response header. In a multi-page audit the verdict is the home page's (roll-up `homepage_primary`, §6.8). Other pages MAY declare `noindex` (a login page, an app screen); such pages are excluded from scoring, not failed.

**Verdict rules.**
- `pass` — none of the three signals disallows indexing of the home page (or, in a single-URL audit, the audited URL).
- `fail` — any of the three signals disallows it.
- `not_checked` — one or more signals could not be retrieved (network error, non-parseable robots.txt).

**Evidence required at full level.**
- `robots_txt_disallows` — boolean, with matched rule text if true.
- `meta_robots_directives` — array of directive strings from the meta tag.
- `x_robots_tag` — the raw header value, or `null`.

**Impact.** High.

**Action category.** auto_deployable.

**Informative references.** RFC 9309; Google Search Central, "Robots meta tag, data-nosnippet, and X-Robots-Tag specifications".

---

#### 5.1.7 seo.sitemap_present

**Detection.** HTTP probe. The implementation checks `/sitemap.xml` at the site root, and parses robots.txt for `Sitemap:` directives.

**Verdict rules.**
- `pass` — at least one reachable sitemap URL is found that returns HTTP 200 with valid sitemap XML.
- `fail` — no sitemap found via either discovery method.
- `not_checked` — robots.txt could not be retrieved AND the default sitemap URL returned a network error.

**Evidence required at full level.**
- `sitemap_url` — the discovered sitemap URL, or `null`.
- `sitemap_reachable` — boolean.
- `sitemap_valid_xml` — boolean.

**Impact.** Low.

**Action category.** auto_deployable.

**Informative references.** sitemaps.org protocol 0.9; RFC 9309.

---

#### 5.1.8 seo.review_signals

**Detection.** Connected lookup via Google Business Profile API. Requires customer GBP OAuth or API key connection.

**Verdict rules.**
- `pass` — average rating ≥ 4.0 AND review count ≥ 25 AND velocity positive AND response rate ≥ 80%.
- `warning` — any single threshold missed.
- `fail` — average rating < 3.5 OR review count < 10 OR response rate < 20%.
- `not_checked` — GBP not connected, business not classified as local-intent, or implementation is operating in unauthenticated mode (e.g., free-tier audit).

**Applicability.** `local_intent_only: true`. See §5.4 for the local-intent classification gate.

**Evidence required at full level.**
- `review_count` — total GBP review count.
- `review_velocity_30d` — net new reviews in the trailing 30 days.
- `average_rating` — numeric rating 0.0–5.0.
- `rating_trend_90d` — one of `positive`, `negative`, `flat`, `unknown`.
- `response_rate` — owner response rate as a percentage.
- `response_time_hours` — median response time in hours.

**Impact.** High.

**Action category.** advisory.

**Informative references.** Google Business Profile API documentation; Google Search Central, "Local SEO best practices".

---

#### 5.1.9 seo.single_h1

**Detection.** DOM structure.

**Verdict rules.**
- `pass` — exactly one `<h1>` is present.
- `warning` — more than one `<h1>` is present.
- `fail` — no `<h1>` is present.
- `not_checked` — the document could not be parsed as HTML.

**Evidence required at full level.**
- `h1_count` — integer.

**Impact.** Medium.

**Action category.** draft_handoff.

**Note.** Before v0.2 this rule was part of `aeo.heading_hierarchy`, which v0.2 removes (ADR Decision 17).

**Informative references.** WHATWG HTML §4.3.6.

---

#### 5.1.10 seo.og_tags

**Detection.** HTML meta tags.

**Verdict rules.**
- `pass` — `og:title`, `og:description` and `og:image` are all present with non-empty `content`.
- `warning` — one or two of them are present.
- `fail` — none is present.
- `not_checked` — the document could not be parsed as HTML.

**Evidence required at full level.**
- `og_title_present`, `og_description_present`, `og_image_present` — booleans.

**Impact.** Low.

**Action category.** auto_deployable.

**Informative references.** The Open Graph protocol (ogp.me).

---

#### 5.1.11 seo.image_alt_coverage

**Detection.** DOM structure.

**Verdict rules.**
- `pass` — the page has no `<img>` elements, or at least 80% of them carry a non-empty `alt` attribute.
- `warning` — 60% to under 80% do.
- `fail` — under 60% do.
- `not_checked` — the document could not be parsed as HTML.

**Evidence required at full level.**
- `images_total`, `images_with_alt` — integers.

**Impact.** Low.

**Action category.** draft_handoff.

**Informative references.** WCAG 2.2 SC 1.1.1.

---

#### 5.1.12 seo.cwv_lcp, seo.cwv_inp, seo.cwv_cls

**Detection.** External lookup of Core Web Vitals for the audited URL (for example Google's PageSpeed Insights). One lookup per audit.

**Verdict rules.** Google's published thresholds:

| Check | `pass` | `warning` | `fail` |
| --- | --- | --- | --- |
| `seo.cwv_lcp` (Largest Contentful Paint) | ≤ 2.5 s | ≤ 4.0 s | > 4.0 s |
| `seo.cwv_inp` (Interaction to Next Paint) | ≤ 200 ms | ≤ 500 ms | > 500 ms |
| `seo.cwv_cls` (Cumulative Layout Shift) | ≤ 0.1 | ≤ 0.25 | > 0.25 |

`not_checked` when no measurement is available (no lookup service configured, the service failed, or it returned no value for the metric). An unmeasured metric MUST NOT be scored.

**Evidence required at full level.**
- `metric_value` — the measured value in the unit above.
- `data_source` — the service, and whether the value is lab or field data.

**Impact.** LCP High; INP and CLS Medium.

**Action category.** advisory.

**Informative references.** web.dev, "Web Vitals"; Google Search Central, "Understanding Core Web Vitals and Google search results".

---

#### 5.1.13 seo.sitemap_noindex_conflict

**Detection.** Composite: the URLs listed in the site's sitemaps, compared with the indexability of the crawled pages.

**Verdict rules.**
- `pass` — no crawled page that a sitemap lists declares `noindex`.
- `warning` — one or more do.
- `not_checked` — no sitemap was found.

This check has no `fail` verdict: the contradiction confuses crawlers but does not block indexing of the rest of the site.

**Evidence required at full level.**
- `conflicting_urls` — array of the listed URLs that declare `noindex`.

**Impact.** Low.

**Action category.** advisory.

**Informative references.** sitemaps.org protocol 0.9; Google Search Central, "Build and submit a sitemap".

---

### 5.2 AEO checks

#### 5.2.1 aeo.faq_schema

**Detection.** JSON-LD parse. The implementation extracts all `application/ld+json` blocks from the document and searches for objects whose `@type` is `FAQPage`.

**Verdict rules.**
- `pass` — at least one `FAQPage` object is present with two or more `mainEntity` questions, each with a non-empty `acceptedAnswer`.
- `warning` — FAQ-structured content is detected heuristically in the visible HTML (question-answer pairs, `<dt>/<dd>` or `<details>/<summary>` patterns) but no `FAQPage` schema is attached.
- `fail` — neither schema nor structured FAQ content is detected on a page whose heuristic classification suggests FAQ intent (URL contains "faq" or similar).
- `not_checked` — the page is not FAQ-oriented and therefore the check does not apply. This verdict is valid here; `not_checked` is not exclusively for implementation errors.

**Evidence required at full level.**
- `schema_found` — boolean.
- `question_count` — integer; count of mainEntity questions in schema if present, else count of detected heuristic questions.

**Impact.** Medium.

**Action category.** auto_deployable.

**Note.** Google deprecated FAQ rich results in standard Search for most content types in May 2026. This check remains valid because FAQ schema continues to inform AI answer engines (ChatGPT, Perplexity, Claude, Google AI Overviews) when extracting structured Q&A content from a page. The impact level reflects the reduced classical-SEO benefit while preserving the check's relevance to AI visibility.

**Informative references.** schema.org FAQPage; Google Search Central, "FAQ structured data".

---

#### 5.2.2 aeo.direct_answer_opening

**Detection.** Content analysis of the home page (roll-up `homepage_primary`, §6.8). The opening is the first non-empty paragraph that is not inside the site header, navigation, footer or an aside. A `<header>` that contains the page's `<h1>` is the page's hero, not site chrome: the paragraph under the headline counts.

**Verdict rules.**
- `pass` — the opening is 20 to 80 words inclusive, does not start with a question word, and contains one of these verbs in its first 15 words: is, are, was, were, be, been, being, have, has, had, do, does, did, provide(s), offer(s), help(s), specialise/specialize, create(s), build(s), deliver(s), make(s).
- `fail` — no opening paragraph is found, or it fails any rule above. The finding states which rule.
- `not_checked` — primary content could not be identified.

The simplest passing form starts with the subject's name: "Acme is accounting software for freelancers that…".

**Evidence required at full level.**
- `first_paragraph_text` — the extracted paragraph text.
- `word_count` — integer.
- `verb_found` — boolean.

**Impact.** Medium.

**Action category.** draft_handoff.

**Note.** v0.1.1 required 40–60 words and "a definitional statement". v0.2 adopts the reference implementation's rule because each part of it can be tested mechanically (ADR Decision 17).

**Informative references.** Liu et al. (2023), "GEO: Generative Engine Optimization", arXiv:2311.09735.

---

#### 5.2.3 aeo.article_schema

**Detection.** JSON-LD parse.

**Verdict rules.**
- `pass` — the document declares `Article`, `NewsArticle`, or `BlogPosting` schema containing at minimum `headline`, `author`, and `datePublished`.
- `fail` — the document's primary content is editorial (identified heuristically by presence of a single long-form body and byline-like structure) but no Article-family schema is declared.
- `not_checked` — the document's primary content is not editorial in nature.

**Evidence required at full level.**
- `schema_found` — boolean.
- `required_properties_present` — array of present properties from the required set.

**Impact.** Medium.

**Action category.** auto_deployable.

**Informative references.** schema.org Article; Google Search Central, "Article structured data".

---

#### 5.2.4 aeo.organization_schema

**Detection.** JSON-LD parse. The check applies site-wide; the implementation MAY satisfy this check by retrieving the site's homepage in addition to the audited URL.

**Verdict rules.**
- `pass` — `Organization` or `LocalBusiness` schema is declared on either the audited URL or the site homepage, containing at minimum `name` and `url`.
- `fail` — no Organization-family schema detected on either page.
- `not_checked` — the homepage could not be retrieved.

**Evidence required at full level.**
- `schema_found` — boolean.
- `has_name` — boolean.
- `has_url` — boolean.

**Impact.** Low.

**Action category.** auto_deployable.

**Informative references.** schema.org Organization; schema.org LocalBusiness.

---

#### 5.2.5 aeo.faq_content

**Detection.** Content analysis and JSON-LD parse. The implementation counts visible question-and-answer pairs in the page's HTML and the `Question` entries with a non-empty `acceptedAnswer` in any `FAQPage` schema, and takes the higher count.

**Verdict rules.**
- `pass` — 8 or more pairs.
- `warning` — 3 to 7 pairs.
- `fail` — fewer than 3 pairs.
- `not_checked` — the document could not be parsed as HTML.

**Evidence required at full level.**
- `pair_count` — integer.

**Impact.** High.

**Action category.** draft_handoff.

**Note.** Visible questions and answers are what AI engines lift. This check scores the content; `aeo.faq_schema` scores the markup that declares it.

**Informative references.** schema.org FAQPage; Liu et al. (2023), arXiv:2311.09735.

---

#### 5.2.6 aeo.question_headings

**Detection.** DOM structure. A question heading is an `<h2>`, `<h3>` or `<h4>` whose text starts with a question word (who, what, where, when, why, how, can, does, do, is, are, will, should, could, would, has, have, which, whose, whom) or ends with "?".

**Verdict rules.** Counted across the site (roll-up `aggregate`, §6.8):
- `pass` — 3 or more question headings.
- `warning` — 1 or 2.
- `fail` — none.
- `not_checked` — no document could be parsed as HTML.

**Evidence required at full level.**
- `question_heading_count` — integer.

**Impact.** Medium.

**Action category.** draft_handoff.

**Informative references.** Google Search Central, "People Also Ask"; the phrasing of questions to AI assistants.

---

### 5.3 GEO checks

**Profiles.** These seven checks are GEO's readiness checks. A report that declares GEO under the Core profile scores them by §6.4. A report that declares GEO under the Extended profile (as the reference implementation does) scores GEO from measured outcomes and reports these checks as evidence only: they MUST NOT then alter the GEO pillar score (§2.4).

#### 5.3.1 geo.llms_txt_present

**Detection.** HTTP probe against `/llms.txt` at the site root.

**Verdict rules.**
- `pass` — the URL returns HTTP 200 with a valid `text/markdown` or `text/plain` body whose structure matches the llms.txt convention (H1 site title, H2 section headers, markdown link lists).
- `fail` — the URL returns a non-200 response, or returns 200 with a body that does not match the convention.
- `not_checked` — the URL could not be reached due to network error.

**Evidence required at full level.**
- `llms_txt_reachable` — boolean.
- `llms_txt_valid` — boolean (structural validity).

**Impact.** Medium.

**Action category.** auto_deployable.

**Informative references.** Answer.AI, "The /llms.txt file" (2024).

**Note.** llms.txt is a proposed convention, not a ratified standard. Its inclusion here reflects observed adoption by AI platforms as of publication date. The check may be deprecated in a future version if the convention is superseded.

---

#### 5.3.2 geo.sameas_authority

**Detection.** JSON-LD parse. The implementation extracts `Organization` or `Person` schema and inspects the `sameAs` array.

**Verdict rules.**
- `pass` — `sameAs` is present and contains at least two URLs whose domains appear in the standard's authoritative-domain list (see Appendix A).
- `warning` — `sameAs` is present but contains fewer than two authoritative URLs, OR contains URLs but none match the authoritative list.
- `fail` — `sameAs` is not present on Organization or Person schema.
- `not_checked` — no Organization or Person schema is present (making `sameAs` inapplicable).

**Evidence required at full level.**
- `sameas_count` — integer; total count of URLs in `sameAs`.
- `authoritative_domains` — array of domains from the authoritative list that are matched.

**Impact.** High.

**Action category.** auto_deployable.

**Informative references.** schema.org `sameAs`; Wikidata, "Items about organizations".

---

#### 5.3.3 geo.directory_presence

**Detection.** External lookup. The implementation queries a declared set of authoritative directories (see Appendix A) using the entity name derived from Organization schema or from the site's primary title.

**Verdict rules.**
- `pass` — the entity is found in at least one declared directory with a matching name and matching URL (where URL is part of the directory record).
- `warning` — the entity is found in at least one directory by name, but the URL does not match or is not declared in the directory.
- `fail` — the entity is not found in any declared directory.
- `not_checked` — no directories were queried (implementation does not support this check) OR all directory queries failed due to source unavailability.

**Evidence required at full level.**
- `directory_sources_checked` — array of source names.
- `listings_found` — array of `{source, record_url, match_type}` objects.
- `sources_timestamp` — per-source ISO 8601 timestamp of the lookup.

**Impact.** Medium.

**Action category.** advisory.

**Informative references.** Wikidata Query Service; Crunchbase API; OpenCorporates API.

---

#### 5.3.4 geo.about_page_depth

**Detection.** Content analysis. The implementation identifies the site's About page by conventional URL patterns (`/about`, `/about-us`, `/company`, `/who-we-are`) or by navigation-link text.

**Verdict rules.**
- `pass` — an About page is identified and contains at least 300 words of substantive text, with the majority of sentences describing the entity (who/what/where/when/founding/purpose).
- `warning` — an About page is identified but is under 300 words, or exceeds 300 words but consists primarily of mission-statement abstractions rather than entity description.
- `fail` — no About page can be identified on the site.
- `not_checked` — the homepage could not be retrieved to discover navigation links.

**Evidence required at full level.**
- `about_page_url` — the discovered URL, or `null`.
- `word_count` — integer.
- `entity_markers` — array of matched markers (`founded`, `headquartered`, `founders`, etc.).

**Impact.** Low.

**Action category.** draft_handoff.

**Informative references.** Google's "About this result" documentation; E-E-A-T guidelines (Search Quality Evaluator Guidelines, Google 2024).

---

#### 5.3.5 geo.entity_consistency

**Detection.** Cross-page. The implementation compares the canonical entity name and primary address across three sources: Organization schema (if present), visible page copy (About, Contact, Footer), and any directory listings returned by `geo.directory_presence`.

**Verdict rules.**
- `pass` — entity name is identical across all available sources after whitespace normalisation, and address matches to the street-and-locality level.
- `warning` — minor divergence only: differences in punctuation (e.g., "Ltd" vs "Ltd."), abbreviation (e.g., "Street" vs "St"), or trailing-slash URL differences.
- `fail` — material divergence: different names, different street addresses, different locality or country.
- `not_checked` — fewer than two of the three sources are available for comparison.

**Evidence required at full level.**
- `canonical_entity_name` — the selected canonical form.
- `name_variants` — array of `{source, value}`.
- `address_variants` — array of `{source, value}`.

**Impact.** Medium.

**Action category.** auto_deployable.

**Informative references.** Moz, "NAP Consistency for Local SEO"; Google Business Profile guidelines.

---

#### 5.3.6 geo.review_platform_presence

**Detection.** External lookup. The implementation checks entity presence on a declared list of industry-relevant third-party review platforms.

**Verdict rules.**
- `pass` — the entity is found on two or more declared platforms.
- `warning` — the entity is found on one declared platform.
- `fail` — the entity is not found on any declared platform.
- `not_checked` — the implementation does not support this check, or all platform queries failed.

**Evidence required at full level.**
- `platforms_checked` — array of platform names queried.
- `platforms_present` — array of platforms where the entity was found.
- `platforms_missing` — array of platforms where the entity was not found.

**Impact.** Medium.

**Action category.** advisory.

**Informative references.** Yelp, TripAdvisor, Trustpilot, G2, Capterra API documentation.

---

#### 5.3.7 geo.inbound_citation_velocity

**Detection.** External lookup against a backlink or brand-mention data source.

**Verdict rules.**
- `pass` — citation count is growing over the trailing period (velocity_direction is positive).
- `warning` — citation count is flat over the trailing period.
- `fail` — citation count is declining over the trailing period.
- `not_checked` — the implementation does not support this check, or the data source was unreachable.

**Evidence required at full level.**
- `citation_count_current` — integer count for the current period.
- `citation_count_prior_period` — integer count for the prior period.
- `velocity_direction` — one of `positive`, `negative`, `flat`, `unknown`.
- `top_citing_domains` — array of domains with highest citation count.

**Impact.** Medium.

**Action category.** advisory.

**Informative references.** Ahrefs API; Moz Links API; Majestic API.

---

### 5.4 Local-intent classification gate

Where a check carries `local_intent_only: true`, conformant implementations MUST classify the business as local-intent or non-local-intent before evaluation. Businesses classified as non-local-intent receive `not_checked` on the check. Classification methodology is implementation-defined; common signals include the presence of a verified Google Business Profile, NAP (name/address/phone) schema on the homepage, or explicit operator declaration during onboarding. Implementations SHOULD document their classification methodology.

In v0.1.1, `seo.review_signals` is the only check carrying `local_intent_only: true`.

---

### 5.5 Threshold summary

This subsection is non-normative. It consolidates every numeric threshold declared in §5.1 through §5.3 into a single table so that implementers and reviewers may audit threshold decisions in one pass. The authoritative definitions remain in the individual check specifications; in the event of any divergence between the prose of §5.1–§5.3 and this summary, the check specification governs.

| Check | Threshold | Verdict boundary |
| --- | --- | --- |
| seo.https | Redirect limit | 10 (RECOMMENDED maximum) |
| seo.title_tag | Title length | 10–70 characters → `pass`; outside → `warning` |
| seo.meta_description | Description length | 50–160 characters → `pass`; outside → `warning` |
| seo.review_signals | Average rating | ≥ 4.0 → `pass` threshold; < 3.5 → `fail` threshold |
| seo.review_signals | Review count | ≥ 25 → `pass` threshold; < 10 → `fail` threshold |
| seo.review_signals | Response rate | ≥ 80% → `pass` threshold; < 20% → `fail` threshold |
| aeo.faq_schema | FAQPage question count | ≥ 2 `mainEntity` questions → `pass` |
| seo.single_h1 | `<h1>` count | exactly 1 → `pass`; > 1 → `warning`; 0 → `fail` |
| seo.image_alt_coverage | Share of images with alt text | ≥ 80% → `pass`; 60–79% → `warning`; < 60% → `fail` |
| seo.cwv_lcp / inp / cls | Core Web Vitals | see §5.1.12 |
| aeo.faq_content | Question-answer pairs | ≥ 8 → `pass`; 3–7 → `warning`; < 3 → `fail` |
| aeo.question_headings | Question headings across the site | ≥ 3 → `pass`; 1–2 → `warning`; 0 → `fail` |
| aeo.direct_answer_opening | Opening paragraph | 20–80 words, no leading question word, a listed verb in the first 15 words → `pass`; otherwise `fail` |
| geo.sameas_authority | Authoritative `sameAs` URLs | ≥ 2 from the authoritative-domain list (Appendix A.3) → `pass`; 1 → `warning` |
| geo.about_page_depth | About-page word count | ≥ 300 words substantive → `pass`; < 300 → `warning` |

Thresholds MAY be revised in any minor version release. Any threshold change MUST be listed explicitly in the change log (Appendix B) with documented rationale. Implementations SHOULD NOT introduce thresholds that diverge from this summary; a local threshold override breaks score comparability across implementations and is incompatible with claiming conformance.

---

## 6. Scoring methodology

### 6.1 Impact bands

Each check is assigned an impact band in its specification. Band values are fixed for version 0.1:

- `high` — 20 points possible.
- `medium` — 10 points possible.
- `low` — 5 points possible.

### 6.2 Verdict points

Each verdict contributes a multiplier to the check's impact band:

- `pass` — 1.0
- `warning` — 0.5
- `fail` — 0.0
- `not_checked` — excluded from scoring entirely.

A check whose verdict is `not_checked` contributes zero to both the earned score and the possible score for its pillar.

### 6.3 Per-check score

For any check with a scored verdict (`pass`, `warning`, `fail`):

```
earned   = impact_band_value * verdict_multiplier
possible = impact_band_value
```

### 6.4 Pillar score

For each pillar P, the pillar score is:

```
pillar_score(P) = ( sum(earned for all checks in P with scored verdicts)
                  / sum(possible for all checks in P with scored verdicts) )
                  * 100
```

A pillar in which every scored check passes produces a pillar score of 100. Versions before v0.2 multiplied by 95; see §6.7.

If every check in a pillar has verdict `not_checked`, the pillar score is `null` and the pillar is excluded from the overall score calculation.

### 6.5 Overall score

The overall score is the arithmetic mean of the pillar scores that are not `null`:

```
overall_score = mean(pillar_score(P) for P in [seo, aeo, geo] where pillar_score(P) is not null)
```

The overall score is on the same 0–100 scale as the pillar scores.

### 6.6 Rounding

All displayed scores MUST be rounded to the nearest integer using round-half-up. Intermediate calculations MUST be performed at full precision. An implementation that rounds intermediates and then sums will produce reports that fail the `scoring-consistent` lint rule.

### 6.7 The pillar scale, and why the 95 cap was removed

Versions 0.1 and 0.1.1 capped every pillar at 95, on the reasoning that the checks are necessary but not sufficient: a site that passes every check has not thereby achieved everything that matters, so no report should say 100.

v0.2 removes the cap (editor's decision, 9 September 2026). The reasoning behind it was sound but the mechanism was wrong. A cap makes the arithmetic say something the checks do not: a site that passes everything is told it lost five points to nothing it can find or fix, and two profiles with different ceilings cannot be compared at all. What the cap was trying to say is now said directly, as a rule about claims (§2.4): a Core pillar score is a readiness claim, 100 means every readiness check passed, and it MUST NOT be presented as a measure of visibility or performance.

**Both profiles use the same scale.** A Core 100 and an Extended 100 are still not the same claim, and implementations MUST NOT present them as equivalent: the first says every readiness check passed, the second that every measured outcome sub-score is at its maximum. See §2.4 and ADR Decisions 16 and 17. Reports produced under v0.1.x with the 95 multiplier are identified by their `standard_version` and MUST NOT be compared with v0.2 scores without rescaling.

### 6.8 Site-level roll-up (v0.2 proposal)

The checks in §5 are defined against a single audited URL. An audit that crawls many pages produces many verdicts for the same check, and how they are combined changes the score more than any weight does. Scoring every page's verdict separately holds a site to requirements no site should meet: a login page has no FAQ, and counting that as a failure lowers the score of a site whose FAQ page is exemplary.

A multi-page audit MUST reduce each check to **one site-level verdict** before applying §6.3–§6.4, using the roll-up rule assigned to the check, and MUST record which rule was used. Per-page verdicts remain in the report as evidence.

| Rule | Site-level verdict | Used for |
|---|---|---|
| `page_average` | The mean of the pages' verdict points (§6.2) is the fraction of the check's points earned. The displayed verdict is the worst page's. | Properties every page should have: title, meta description, canonical, image alt text. |
| `best_page` | The best page's verdict. | Content a site needs somewhere, not everywhere: FAQ content and FAQ markup. |
| `aggregate` | Counts are summed across pages and judged against the check's thresholds. | Countable features spread across a site: question-style headings. |
| `homepage_primary` | The home page's verdict; if the home page was not judged, the best other page's. | What a site says about itself as a whole: its opening statement, its organisation markup. |
| `site_wide` | The worst page's verdict. | Properties one failure breaks: HTTPS. |
| `external_lookup` | One verdict per audit, however many pages repeat the lookup. | Checks answered by a third party, not by a page. |

Pages that return an error, or that declare `noindex`, MUST be excluded from roll-up: they are not offered to search or AI engines and say nothing about the site's readiness. The assignment of rules to checks is part of the scoring methodology and falls under `methodology_ref` (§7.4): changing it MUST increment the reference.

**Assignment.** Each check's roll-up rule (editor's decision, 26 November 2026; these are the reference implementation's assignments):

| Rule | Checks |
| --- | --- |
| `site_wide` | `seo.https`, `seo.mobile_viewport`, `seo.sitemap_noindex_conflict`, `geo.sameas_authority` |
| `homepage_primary` | `seo.robots_indexability`, `aeo.direct_answer_opening`, `aeo.organization_schema` |
| `page_average` | `seo.title_tag`, `seo.meta_description`, `seo.canonical_url`, `seo.single_h1`, `seo.og_tags`, `seo.image_alt_coverage` |
| `best_page` | `aeo.faq_content`, `aeo.faq_schema`, `aeo.article_schema`, `geo.directory_presence`, `geo.about_page_depth` |
| `aggregate` | `aeo.question_headings` |
| `external_lookup` | `seo.cwv_lcp`, `seo.cwv_inp`, `seo.cwv_cls`, `seo.sitemap_present`, `seo.review_signals`, `geo.llms_txt_present`, `geo.entity_consistency`, `geo.review_platform_presence`, `geo.inbound_citation_velocity` |

`aeo.article_schema` takes `best_page` because it applies only to editorial pages; a site with no editorial page reports it `not_checked`. A check added in a later version MUST be assigned a rule when it is added.

---

## 7. Audit report format

The audit report is a single JSON document. Its canonical shape is defined by the JSON Schema at `https://raw.githubusercontent.com/Cloud-Wifi/fixmyseo-standards/main/audit-report.schema.json`. This section describes the shape informally.

### 7.1 Top-level structure

```json
{
  "standard_version": "0.1",
  "level": "full",
  "audited_url": "https://example.com/page",
  "timestamp": "2026-05-20T10:30:00Z",
  "implementation": {
    "name": "FixMySEO Reference Engine",
    "version": "1.0.0"
  },
  "checks": {
    "seo.https": {
      "verdict": "pass",
      "action_category": "auto_deployable",
      "evidence": { "final_url": "https://example.com/page", "final_protocol": "https" }
    },
    "seo.mobile_viewport": {
      "verdict": "pass",
      "action_category": "auto_deployable",
      "evidence": { "viewport_value": "width=device-width, initial-scale=1" }
    },
    "seo.review_signals": {
      "verdict": "not_checked",
      "action_category": "advisory",
      "evidence": {
        "truncation_reason": "GBP not connected — unauthenticated audit mode. Connect Google Business Profile to enable this check."
      }
    },
    "geo.review_platform_presence": {
      "verdict": "warning",
      "action_category": "advisory",
      "evidence": {
        "platforms_checked": ["Yelp", "Trustpilot", "Google Maps"],
        "platforms_present": ["Google Maps"],
        "platforms_missing": ["Yelp", "Trustpilot"]
      }
    },
    "geo.inbound_citation_velocity": {
      "verdict": "pass",
      "action_category": "advisory",
      "evidence": {
        "citation_count_current": 142,
        "citation_count_prior_period": 118,
        "velocity_direction": "positive",
        "top_citing_domains": ["example-news.com", "industry-blog.org"]
      }
    }
    /* 15 more checks at standard or full level */
  },
  "scoring": {
    "pillar_scores": { "seo": 87, "aeo": 72, "geo": 54 },
    "overall_score": 71,
    "overall_score_semantics": "Structural conformance across 20 checks in three pillars. Does not measure actual citation rate on generative AI platforms."
  },
  "methodology": {
    "engine_version": "1.0.0",
    "data_sources": [
      { "name": "Wikidata", "queried_at": "2026-05-20T10:30:12Z" },
      { "name": "Crunchbase", "queried_at": "2026-05-20T10:30:14Z" }
    ]
  }
}
```

### 7.2 Field requirements by level

At the `minimal` level, `standard_version`, `audited_url`, `timestamp`, and at least one `checks.*` entry are required. Everything else is optional.

At the `standard` level, every check listed in the front matter `checks` map MUST be present with a valid verdict.

At the `full` level, every check MUST additionally include an `evidence` object containing its declared `evidence_required` fields. The `scoring` block is required and MUST include `overall_score_semantics` — a single-sentence plain-language statement of what the overall score measures and what it does not. The `methodology` block is required. Every external lookup MUST have a timestamp.

The `overall_score_semantics` requirement exists to prevent the score from being read as more than it is. An audit score is a structural indicator, not a measurement of real-world AI visibility outcomes. A conformant implementation at the `full` level exposes this distinction at the point of display, not in footnotes. An implementation MAY use the exact default sentence shown in §7.1; an implementation MAY provide its own wording, provided the wording is truthful about what the score does and does not measure.

### 7.3 Non-standard check extensions

Implementations MAY include additional checks beyond the twenty-eight defined here. Such checks MUST be namespaced outside the three pillar prefixes (for example, `ext.vendor.custom_check`). Non-standard checks MUST NOT contribute to pillar or overall scores. A validator encountering a non-standard check will emit an `info`-severity finding, not an error.

### 7.4 Confidence and methodology reference

At the `full` conformance level, audit reports MUST include two additional top-level fields: `confidence` and `methodology_ref`.

**`confidence`** is a string enum with two values:

- `"high"` — all in-scope checks at the claimed conformance level were evaluated with their primary detection method; no `not_checked` verdicts appear for reasons attributable to implementation limitations (network error and unauthenticated-mode `connected` checks are exempt).
- `"low"` — one or more in-scope checks were evaluated with a proxy or fallback detection method, or the audit is partial (see §8.2) for reasons beyond the defined exemptions.

Implementations MAY define sub-levels (e.g., `"medium"`) in their own schema extensions, but MUST map to `"high"` or `"low"` in the standard `confidence` field for cross-implementation comparability.

**`methodology_ref`** is a string in the format `"<engine-id>/v<major>.<minor>"` that identifies the scoring engine and version used to produce the audit. The reference MUST be stable: the same `methodology_ref` value MUST produce the same score from the same verdicts on any conformant implementation declaring it. When the scoring methodology changes materially — new weights, new sub-score families, a changed pillar formula — the `methodology_ref` MUST be incremented.

Example:

```json
{
  "standard_version": "0.1",
  "profile": "extended",
  "confidence": "high",
  "methodology_ref": "seo-scoring/v0.1",
  ...
}
```

Validator rule `methodology-ref-present` (VALIDATOR.md §3.12) enforces the presence of `methodology_ref` at the `full` level. The `confidence` field is required at `full`; at `standard` it is optional but RECOMMENDED.

---

## 8. Truncation and confidence

### 8.1 When an audit is complete

An audit is **complete** when every check declared at its conformance level has a verdict of `pass`, `warning`, or `fail` — i.e., no `not_checked` verdicts for in-scope checks. A complete audit at the `standard` level is the default presentational form.

### 8.2 When an audit is partial

An audit is **partial** when at least one in-scope check has verdict `not_checked` for reasons other than inapplicability. A partial audit is still conformant, but the pillar or overall score it produces is computed over fewer checks than a complete audit, and the two are not directly comparable.

An implementation producing a partial audit SHOULD expose the partial nature in any presentation of the score — for example, displaying "72 (partial)" rather than "72" alone.

### 8.3 When an audit is truncated

An audit is **truncated** when the implementation terminated before evaluating all in-scope checks (crash, timeout, rate limit, interrupted network). A truncated audit MUST declare its truncation explicitly, either by including fewer checks than the conformance level requires (in which case the validator rejects it as non-conformant) or by including them with verdict `not_checked` and a `truncation_reason` field in the evidence block.

### 8.4 Minimum viable audit

The minimum data required to produce a meaningful score is:

- At least one pillar with at least 40 points of scored possible value.
- Coverage of at least one `high`-impact check.

An implementation SHOULD refuse to emit a score for audits below this threshold, and SHOULD emit only the individual check verdicts, with a note that the score is not computable.

### 8.5 Per-check `measured_at`

At the `full` conformance level, every check entry MUST include a `measured_at` field: an ISO 8601 timestamp recording when the check's primary evidence was collected. This is distinct from the top-level `timestamp`, which records when the audit report was assembled.

`measured_at` is particularly important for checks that involve external lookups (`external_lookup` and `gbp_api` detection methods), where the evidence may have been cached or collected in a prior session. For `lab` checks performed in a single synchronous crawl, `measured_at` MAY equal the top-level `timestamp`.

Example:

```json
"geo.directory_presence": {
  "verdict": "pass",
  "measured_at": "2026-05-20T10:30:14Z",
  "evidence": { ... }
}
```

The `measured_at` field enables downstream consumers to detect stale verdicts (see §8.6) and to reconstruct the audit's evidence freshness profile.

### 8.6 Verdict validity windows

A verdict's evidentiary basis expires after a defined period. A verdict whose `measured_at` exceeds its validity window is **stale**. Stale verdicts MUST NOT be presented as current without explicit disclosure.

Validity windows by measurement type:

| Measurement type | Validity window |
|---|---|
| `lab` | 90 days |
| `field` | 30 days |
| `connected` | 30 days |

An audit report containing one or more stale verdicts (at the time of consumption, not at the time of report generation) MUST be flagged by the validator with the `stale-verdict` finding (VALIDATOR.md §3.11). Implementations consuming stored audit reports MUST check `measured_at` against the consumption timestamp before presenting scores.

A re-audit that refreshes some but not all checks produces a partial-freshness report. Such a report MUST declare `confidence: "low"` (§7.4) regardless of the verdict distribution.

---

## 9. Versioning and change control

### 9.1 Semantic versioning

This standard uses semantic versioning with the following semantics:

- **Major version bump** — a breaking change. Removes or fundamentally alters an existing check, verdict state, pillar definition, or scoring rule in a way that renders v(current) conformance invalid at v(next).
- **Minor version bump** — an additive change. Introduces new checks, new optional evidence fields, new conformance levels, or new informative references.
- **Patch version bump** — a clarification. Prose edits, corrections to informative references, or non-behavioural fixes.

### 9.2 Deprecation

A check may be deprecated in a minor or patch release by setting `deprecated: true` and `deprecation_reason: <string>` in its front-matter entry. Deprecated checks remain in the spec for at least two minor versions before removal. Removal requires a major version bump. The validator treats deprecated checks as valid but emits a warning in the output.

### 9.3 Change log

Every release — major, minor, or patch — MUST be accompanied by an entry in Appendix B. Each entry lists the version number, release date, every added/modified/removed item with a rationale, any breaking changes, and a migration guide if breaking changes are present.

### 9.4 Pinning

Implementations MUST declare the `standard_version` against which they produce audits. A validator invocation targets a specific version; mixing versions within a single audit is malformed. Exported schema URLs are versioned (`/v0.1/audit-report.schema.json`) and are immutable after publication.

---

## 10. Validation and conformance

### 10.1 Validator reference implementation

The reference validator is published as the npm package `@fixmyseo/standard`. To validate an audit report against this Standard:

```bash
npx @fixmyseo/standard@0.1 lint --level standard my-audit.json
```

The `--level` flag accepts `core`, `standard`, or `strict` (see §4 for level definitions). The validator returns exit code 0 on conformance, non-zero on violation, and writes a structured report to stdout. Exit code 2 indicates a tool error rather than a conformance failure.

### 10.2 Claiming conformance

An implementation claiming AI Visibility Audit Standard conformance MUST:

1. Run the validator against a representative audit output at the claimed level.
2. Achieve zero errors at that level.
3. State the claimed level and the standard version in any public representation of conformance.
4. Re-verify conformance within thirty days of any spec version bump that affects the implementation.

### 10.3 Conformance badges

Implementations conformant at any level may display a badge. Badge SVGs are provided in the `badges/` directory of the spec repository at `https://github.com/Cloud-Wifi/fixmyseo-standards`.

Implementers self-attest conformance and include the badge in their own documentation. A formal hosted badge service is not part of v0.1; an implementer's claim of conformance can be verified by running the reference validator against the implementer's published audit report output.

### 10.4 Implementations directory

A directory of conformant implementations is maintained in `IMPLEMENTATIONS.md` at the root of the spec repository. Implementers who wish to be listed should open a pull request adding their implementation to that file. Listing is alphabetical and includes the conformance level and last-verified date. Inclusion is free and open to all implementers, including commercial competitors of the reference implementation.

---

## Appendix A — Informative references

### A.1 Normative references (for RFC 2119 terminology and related)

- **BCP 14** — RFC 2119 and RFC 8174, "Key words for use in RFCs to Indicate Requirement Levels".
- **RFC 9110** — "HTTP Semantics".
- **RFC 9309** — "Robots Exclusion Protocol".
- **RFC 6596** — "The Canonical Link Relation".

### A.2 Informative references (background)

- WHATWG HTML Living Standard — https://html.spec.whatwg.org/
- schema.org vocabulary — https://schema.org/docs/full.html
- Google Search Central documentation — https://developers.google.com/search/docs
- Google Search Quality Rater Guidelines (2024) — E-E-A-T framework.
- WCAG 2.2 — https://www.w3.org/TR/WCAG22/
- Liu, et al. (2023). "GEO: Generative Engine Optimization". arXiv:2311.09735.
- Answer.AI (2024). "The /llms.txt file". https://llmstxt.org
- sitemaps.org — Protocol 0.9. https://www.sitemaps.org/protocol.html

### A.3 Authoritative-domain list (for `geo.sameas_authority`)

The following domains qualify as authoritative for the purpose of the `geo.sameas_authority` check in v0.1:

- wikidata.org
- wikipedia.org (all language subdomains)
- crunchbase.com
- linkedin.com (company pages only)
- opencorporates.com
- companieshouse.gov.uk
- sec.gov (EDGAR)
- bloomberg.com (company profile pages)
- reuters.com (company profile pages)

This list is revisable in any minor release. Additions require documented rationale in the change log.

### A.4 Authoritative directories (for `geo.directory_presence`)

The following directories are queryable for the `geo.directory_presence` check in v0.1:

- Wikidata (via the SPARQL endpoint at query.wikidata.org)
- Crunchbase (via the Crunchbase Basic API)
- OpenCorporates (via the OpenCorporates API)
- Companies House (for UK-registered entities)

An implementation MAY declare additional directories and include them in evidence. The standard-defined set is the minimum for a conformant `geo.directory_presence` evaluation at the `full` level.

---

## Appendix B — Change log

### v0.2-draft, revision 2 — 2026-11-26

Proposal. Not yet released. Adds to the 10 October draft below.

**Added.**

- §2.4 Profile declaration: `profile` may be an object naming the profile of each pillar (`{"seo": "core", "aeo": "core", "geo": "extended"}`) as well as a single string. The reference implementation scores SEO and AEO from crawl checks and GEO from measured AI answers; a single profile could not describe it truthfully (ADR Decision 17).
- §2.4 "What each profile claims": a Core pillar score is a readiness claim, an Extended pillar score an outcome claim. A Core score MUST NOT be described as a measure of ranking, visibility or citation performance. Outcome measurements MAY accompany a Core score as evidence without altering it.
- New specification `ai-answer-measurement/v0.1`: the measurement contract for citation rate, mention rate and share of voice. Referenced normatively from §2.4.

**Resolved in this revision** (editor's decisions of 9 September 2026, confirmed 26 November 2026): the pillar cap of 95 is removed, and both profiles score 0–100 (§6.4, §6.7; front matter `pillar_formula` and `pillar_cap`); the validity window for `field` and `connected` verdicts is 30 days, not 60 (§8.6). **Breaking:** a v0.1.x report rescored under v0.2 rises by a factor of 100/95.

**Check list reconciled** (editor's answers, 26 November 2026): added `seo.single_h1`, `seo.og_tags`, `seo.image_alt_coverage`, `seo.cwv_lcp`, `seo.cwv_inp`, `seo.cwv_cls`, `seo.sitemap_noindex_conflict`, `aeo.faq_content`, `aeo.question_headings`; removed `aeo.heading_hierarchy` (its `<h1>` rule moves to `seo.single_h1`); `aeo.direct_answer_opening` lowered to Medium and its rule replaced with the reference implementation's (20–80 words, no leading question word, a listed verb in the first 15 words); `seo.robots_indexability` judged on the home page; GEO readiness checks are evidence only when GEO is declared Extended; every check assigned a roll-up rule (§6.8). The standard now has twenty-eight checks.

### v0.2-draft — 2026-10-10

Proposal. Not yet released. Changes listed here are open for review and subject to revision.

**Added.**

- §1.3 Non-goals extended with a permanent out-of-scope list: responsiveness targets, AFR loop mechanics, label bands, display rules, scan cadences, and score-change communications are non-normative and MUST NOT be encoded as conformance requirements (D5 — scope guardrails).
- §2.4 Conformance profiles: Core and Extended. Core uses the twenty lab checks with the existing formula and cap 95. Extended adds sub-score families, field-data inputs, and weight renormalization with cap 100. `profile` field required at `standard` and `full` levels. Resolves the two-model ambiguity identified in ADR Decision 16 (D3).
- §6.7 Core/Extended cap asymmetry note: explains that 95 (Core) and 100 (Extended) are not equivalent claims and MUST NOT be presented as such (D4).
- §7.4 `confidence` and `methodology_ref` as required fields at the `full` conformance level. `confidence: "high" | "low"` encodes whether the primary detection method was used for all in-scope checks. `methodology_ref` is a stable engine-version identifier; it MUST be incremented when the scoring methodology changes (D2).
- §8.5 Per-check `measured_at` field: ISO 8601 timestamp of evidence collection, required at the `full` level. Enables downstream consumers to detect stale verdicts independently of the top-level report timestamp (D1).
- §8.6 Verdict validity windows: `lab` 90 days, `field` and `connected` 60 days. Verdicts exceeding their window are stale; validator rule `stale-verdict` flags them. Partial-freshness reports (some checks refreshed, others stale) MUST declare `confidence: "low"` (D1).
- VALIDATOR.md: rules `stale-verdict` (3.11), `methodology-ref-present` (3.12), `profile-declared` (3.13). Rule summary table updated.
- `audit-report.schema.json`: `profile`, `measured_at`, `confidence`, `methodology_ref` properties added.
- ADR Decision 16 (methodology-adr/v0.1.md): conformance profiles rationale and consequences.

**Changed.**

- Front matter `version` bumped to `"0.2-draft"`. This document supersedes v0.1.1 when ratified.
- §2.3 Conformance levels prose unchanged; §2.4 is a new additive section.
- Appendix B: this entry.

**Breaking changes.** `profile` is required at `standard` and `full` levels; existing v0.1.x audit reports lacking `profile` will fail the `profile-declared` validator rule under v0.2. **Migration:** add `"profile": "core"` to any existing audit report that uses the §6.4 formula.

**Migration guide.** Implementations using only the §6.4/§6.5 scoring formula declare `"profile": "core"`. Implementations using sub-score families with weight renormalization declare `"profile": "extended"`. No check IDs, verdict vocabulary, impact bands, or pillar assignments have changed.

---

### v0.1.1 — 2026-05-20

Documentation updates.

**Added.** `action_category` field to all check front matter and prose specifications, establishing a three-value vocabulary (`auto_deployable`, `draft_handoff`, `advisory`). Three new checks: `seo.review_signals` (GBP review health, connected measurement), `geo.review_platform_presence` (third-party platform presence, field measurement), `geo.inbound_citation_velocity` (citation growth velocity, field measurement). `measurement_type: connected` vocabulary extension (Appendix C.8). `geo.sameas_authority` two-layer behaviour note (Appendix C.7). Local-intent classification gate (§5.4). `seo.review_signals` rows in threshold summary (§5.5). Conformance check count updated 17 → 20 throughout.

**Changed.** `aeo.faq_schema` impact downgraded High → Medium; deprecation note added reflecting Google's May 2026 withdrawal of FAQ rich results from standard Search. §10 Conformance testing rewritten to remove `validate.fixmyseo.io` references and `standard.fixmyseo.io/implementations`. `$id` URI in `audit-report.schema.json` updated to GitHub raw URL. `canonical_url` in STANDARD.md front matter updated to GitHub permalink. §7 example JSON expanded to illustrate `action_category` and new checks including `not_checked` for unauthenticated `seo.review_signals`.

**Removed.** All hosted-endpoint references (`*.fixmyseo.io`) from STANDARD.md, VALIDATOR.md, and README.md.

**Breaking changes.** None. Check IDs, verdict vocabulary, scoring methodology, and conformance level definitions are unchanged.

**Migration guide.** Existing conformant implementations remain conformant. Implementations that wish to support the three new checks may add them at any time; the checks are additive and scored only if present. Implementations operating in unauthenticated mode MUST return `not_checked` for `seo.review_signals` (and any other `connected` measurement checks added in future versions).

---

### v0.1 — 2026-04-23

Initial release.

**Added.** All seventeen launch checks across SEO (7), AEO (5), and GEO (5) pillars, each carrying a `measurement_type: lab` declaration. Three conformance levels (minimal, standard, full). Scoring methodology with impact bands, verdict multipliers, and pillar cap of 95. `overall_score_semantics` requirement at the `full` level. Threshold summary (§5.4). Audit report JSON structure. Versioning and deprecation policy. Validator interface specification. Reference-implementation designation.

**Rationale.** Seventeen checks is a deliberate choice. Fewer than fifteen produces a standard too thin to be useful. More than twenty produces an implementation barrier too high for adoption. Seventeen balances coverage and practicality, with the understanding that minor versions will expand the set as new checks are validated.

**Breaking changes.** Not applicable to initial release.

**Migration guide.** Not applicable to initial release.

---

## Appendix C — Open questions and research agenda

This appendix is non-normative. It records what v0.1 does not answer, and flags items under consideration for v0.2 and beyond. An open question here is neither a commitment to address it nor a promise to leave it alone; it is a record of the editor's awareness.

### C.1 Lab measurement and the absent field layer

Every v0.1 check carries `measurement_type: lab` — every check is a synthetic observation derived from a single crawl or a single declared external lookup. A lab-only standard measures whether a site is structurally eligible for AI visibility; it does not measure whether AI visibility is actually achieved. The two are not the same, and the distinction will determine how v0.1 is read.

The gap matters. A site can pass every structural check in this standard and still fail to be cited by any generative AI platform, because citation depends on factors outside structure — content quality, editorial credibility, inbound reference velocity, platform-specific training data inclusion, topic competitiveness. Conversely, a site can fail several structural checks and still be routinely cited, because a platform's retrieval model happens to index it.

The intended future shape of the standard is a two-layer structure: lab checks (the current seventeen) plus a future field-measurement layer that queries generative AI platforms directly and records actual citation rates over a declared window. The two layers produce independent scores that sit side by side in the report. Divergence between them — high lab, low field — is diagnostic information, not a flaw in either measurement.

Introducing field measurement waits on three preconditions: (1) stable, documented, generally-available platform APIs or scraping-permission frameworks that do not depend on a single vendor's goodwill; (2) a statistically defensible methodology for selecting query sets per site, because citation rate is meaningful only relative to a defined question universe; (3) a privacy and attribution framework that lets implementations share field data without exposing their query sets to reverse engineering. None of the three is resolved as of publication.

Candidate v0.2 checks once preconditions are met: `geo.citation_rate_perplexity`, `geo.citation_rate_openai`, `geo.citation_rate_anthropic`, `geo.citation_rate_google_ai_overviews`. Each would carry `measurement_type: field`.

### C.2 CrUX-style enrichment of lab checks

Independent of the citation-rate question above, several SEO and AEO lab checks could be strengthened by incorporating existing field-data sources such as the Chrome User Experience Report. A page's actual time-to-first-byte from real visitors is a better signal than a single synthetic probe from a single location. v0.1 uses only synthetic observations to keep implementation barriers low. A v0.2 may introduce an optional `field_data` evidence field on lab checks that benefit from it, with synthetic remaining the primary signal and field enrichment as a quality upgrade.

### C.3 Multilingual and internationalisation signals

v0.1 does not include checks for `hreflang`, language declaration consistency, or locale-appropriate schema. A site serving multiple locales currently scores identically whether its hreflang implementation is correct or absent. This is a known gap and a strong candidate for v0.2.

### C.4 Accessibility overlap

Several AEO checks (heading hierarchy, direct-answer openings) overlap with accessibility requirements defined by WCAG. The standard does not claim accessibility conformance. A future version may include informative references to specific WCAG success criteria to help implementers and consumers understand the overlap.

### C.5 Temporal validity of evidence

The standard does not currently specify how long a piece of evidence remains valid for purposes of re-auditing. A check verdict derived from an evidence lookup two months ago is labelled the same as one derived from a lookup two minutes ago. Some form of `evidence_freshness` metadata is under consideration for v0.2.

### C.6 Reference implementation transparency

The reference implementation is designated in §10.3 but its internal behaviour for edge cases (e.g., how it decides whether a page's content is "editorial" for `aeo.article_schema`) is specified only in prose. A companion document listing the reference implementation's heuristic thresholds, updated alongside each spec release, is under consideration.

---

### C.7 `geo.sameas_authority` — two-layer behaviour

The `geo.sameas_authority` check has two underlying failure modes that share a single verdict in v0.1.1:

1. **Schema layer.** The entity exists in an authoritative source (Wikidata, Crunchbase, etc.) but the `sameAs` array on the entity's own schema does not link to it. This is auto-deployable — the conformant implementation can add the `sameAs` reference to the entity's published schema.

2. **Field layer.** The entity does not exist in any authoritative source. The `sameAs` array cannot reference what does not exist. The customer must first establish the entity in an authoritative source (typically Wikidata or Crunchbase) before any `sameAs` link is meaningful. This is advisory.

Conformant implementations SHOULD distinguish these two failure modes in their finding output. A future minor release of the Standard MAY split `geo.sameas_authority` into two distinct checks; v0.1.1 retains the single check for backward compatibility.

---

### C.8 `measurement_type: connected` vocabulary extension

v0.1.1 introduces a third `measurement_type` value: `connected`. The full vocabulary:

- `lab` — synthetic crawl observation. No external API calls. No customer account required. Examples: schema presence checks, heading hierarchy, meta tags.
- `field` — external lookup against a public or semi-public API. No customer account required. Examples: backlink data, directory presence lookups, third-party platform existence checks.
- `connected` — measurement requires customer OAuth or API key connection to a third-party service. Cannot be performed in unauthenticated mode. Examples: Google Business Profile review data, Search Console performance data.

Conformant implementations MUST return `not_checked` for `connected` checks when operating in unauthenticated mode (e.g., free-tier audits, demonstration mode, or any audit performed without the required customer credentials). Implementations SHOULD make the unauthenticated-mode status visible to the audit consumer.

---

*— End of document —*

*AI Visibility Audit Standard v0.2-draft · Cloud WiFi Limited · CC-BY 4.0 · Published 2026-04-23 · Updated 2026-10-10*
