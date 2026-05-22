# Project Blueprint (Selected Topic Package 1)

## Selected Topic

**Open Science Practices -> Scholarly Impact and Credibility**

## Core Research Questions

- RQ1: Do open data and open code practices improve citation impact?
- RQ2: Through which mechanisms (e.g., transparency signal, discoverability) do these effects occur?
- RQ3: Are there disciplinary and journal-tier differences in effect magnitude?

## Theoretical Positioning

- Mertonian scientific norms (communalism, organized skepticism)
- Signaling theory (open artifacts as quality/credibility signals)
- Knowledge diffusion logic (lower access barriers -> broader reuse)

## High-Level Hypotheses (Draft)

- H1: Articles with open data and/or open code exhibit higher subsequent citation counts.
- H2: The positive effect is mediated by transparency-related credibility signals.
- H3: The effect is stronger in method-intensive disciplines.

## Data Strategy (Initial)

- Unit: Article-level panel/cross-sectional observation.
- Candidate sources: OpenAlex/Crossref + journal policy metadata.
- Outcome variables: 2-year citations, altmetric signals (optional).
- Controls: team size, country, funding, OA status, reference count, journal indicators.

## Analytical Strategy (Initial)

- Count models (negative binomial/Poisson with overdispersion diagnostics).
- Robustness: PSM, fixed effects (discipline/year), alternative outcomes.
- Optional extension: policy-change quasi-experimental setup.

## Threats to Validity

- Self-selection/endogeneity in openness adoption.
- Measurement heterogeneity across fields.
- Policy confounding at journal level.

## Mitigation Plan

- Propensity score matching and sensitivity tests.
- Multi-specification robustness framework.
- Pre-analysis plan and transparent model registry.
