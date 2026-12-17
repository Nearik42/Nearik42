# Erik Waldenmaier

I design, build and run AI automation for day-to-day operations: checking documents,
preparing decisions, and handing them to a person for approval before anything goes out.

Before that I spent close to three years in venture capital at Companisto: 23 financing
rounds, 11 of them as lead. There I rebuilt our own investment reviews with AI and helped
colleagues across teams use it in their work.

[erik-waldenmaier.de](https://erik-waldenmaier.de/) · [LinkedIn](https://www.linkedin.com/in/erik-waldenmaier/)

## Work systems

These run on client documents or my own data, so the code stays private. What they do:

- **Quick DD** – first-pass review of pitch decks. Extracts the claims and checks them
  against the commercial register, patent register, Bundesanzeiger, insolvency and
  sanctions lists, each finding with its source. Measured against gold labels, with a
  second model family as cross-check. [Demo](https://scan.dd-assistant.de/demo)
- **Buyer Q&A for sell-side M&A** – answers buyer questions from the data room with source
  citations; extracts financial figures to a fixed schema and reviews every answer before
  it is shown. MVP with an M&A advisory.
- **Context and approval system for my own work** – mail triage and reply drafts, calendar,
  tasks, read-only bank data through a local model. Nothing is sent or written without my
  approval. In daily use since June 2026.
- **Lead research pipeline** – company research, fit and intent scoring with a quote for
  every rating, handover to HubSpot.

## Research on open data

The same way of working, tested where a wrong result looks like a discovery.

- **[Exoplanet search in TESS data](https://github.com/Nearik42/exoplanet-search-tess)** –
  searched 1,050 M dwarfs: 35 candidates, all false positives; a calibration test then showed
  how much the first pipeline missed, and what changed as a result.
- **[Antimicrobial peptides with ESM-2](https://github.com/Nearik42/amp-discovery-esm2)** –
  screens public metagenomes from extreme environments with a protein language model. Model
  card with frozen benchmarks and known weaknesses; no candidate has been tested in a lab, and
  the repository says so.
- **[ExoExplorer](https://github.com/Nearik42/exo-explorer)** – browse 6,000+ exoplanets from
  NASA data: [exo-explorer.com](https://www.exo-explorer.com)

## How I work

- I own requirements, architecture, data flows, tests and operations. Coding agents
  (Claude Code, Codex) write most of the code, with a second model reviewing it. That is
  why the contribution graph is high.
- Nothing goes live without an eval: golden sets, an LLM judge, cross-checks, tracing.
- Financial and personal data stay on a local model or EU hosting.
