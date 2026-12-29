# SolarMarketInsightMesh

**Status: candidate concept — product implementation and release readiness are deferred.**

SolarMarketInsightMesh is a proposed solar-energy market-intelligence workspace for organizing demand, project-pipeline, installed-capacity, pricing, policy, supply-chain, and investment-related signals. Target geography, primary buyer, and the first decision workflow have not yet been selected or validated.

This repository is a prepared engineering foundation only. It does not collect or license market data, forecast supply, demand, or prices, assess project pipelines, or recommend investments. No authoritative source catalogue, update service, forecast benchmark, customer workflow, or production integration is connected.

## Proposed scope

The candidate concept may bring together:

- Installed capacity and generation/demand indicators.
- Solar project pipelines, stage definitions, and development signals.
- Market pricing and relevant supply-chain indicators.
- Policy and regulatory source tracking.
- Scenario and investment-related context with explicit uncertainty and provenance.

These are proposed information domains, not implemented product features or verified market coverage. The first geography, market segment, time horizon, and user decision remain open.

## Evidence and data requirements

Any future implementation must begin with an authoritative source inventory. Each source needs documented ownership, licensing and redistribution rights, provenance, update cadence, revision history, geography/segment coverage, units, and quality indicators.

Data freshness must be explicit. The product must distinguish current observations, stale or delayed inputs, historical revisions, modeled estimates, scenarios, and opinion. Missing or stale data must not be presented as a complete market view.

Forecasting, if later justified, requires documented baselines, uncertainty intervals, backtesting, out-of-sample validation, scenario assumptions, and known limitations. No causal or predictive claim should be made without suitable evidence.

## Decision and financial boundaries

The proposed workspace is for organizing and contextualizing market information. It must not be treated as investment advice, a guarantee of market outcomes, or a substitute for independent financial, legal, regulatory, or technical due diligence.

It does not currently produce investment recommendations, expected returns, project valuations, or guaranteed market forecasts. Any future modeled signal must be clearly separated from source facts and human judgment, with uncertainty and provenance visible.

## Readiness gates

Product implementation remains deferred until the project has:

1. A named accountable owner and direct evidence for a distinct buyer/user and validated decision workflow.
2. Explicit target geographies, segments, time horizons, units, and market definitions.
3. An authoritative source inventory with licensing and redistribution rights, provenance, update cadence, revisions, coverage, and quality indicators.
4. Defined data models for installed capacity, projects and pipeline stages, generation/demand, prices, policy, supply chain, and investment-related signals.
5. Forecast methodology with baselines, uncertainty intervals, backtesting, out-of-sample validation, scenario assumptions, and known limitations.
6. Clear separation between factual market data, modeled estimates, scenarios, and opinion; no unsupported causal claims.
7. Privacy, tenant isolation, access controls, retention/deletion, audit, and secure integration boundaries.
8. Representative source-grounded fixtures, freshness/staleness tests, reconciliation, reproducible benchmarks, and security testing.
9. Evidence of non-overlap with shared analytics, geospatial, optimization, pricing, and financial-reconciliation capabilities, plus an approved distribution/support/naming strategy.

See [product readiness](docs/PRODUCT-READINESS.md) and [project positioning](docs/project-positioning.md) for the current decision and evidence requirements.

## Explicit non-claims

No authoritative data coverage, forecast accuracy, investment recommendation, investment outcome, regulatory interpretation, customer adoption, or production availability is implemented or verified.

## Repository and engineering foundation

The repository includes a shared engineering baseline and agent guidance inherited from the GitHub Repository Bootstrap template. Those files provide repository governance and development scaffolding; they are not SolarMarketInsightMesh product capabilities. Product-specific documentation and decisions remain repository-owned.

For contribution and repository workflow requirements, start with [AGENTS.md](AGENTS.md). Do not interpret engineering scaffolding, templates, or Skills as evidence of market-data coverage or product implementation.
