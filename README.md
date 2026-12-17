# Erik Waldenmaier

I automate processes end to end with AI. I take a workflow apart, decide which steps a model,
a rule or a person should handle, build the pipeline, run it on my own infrastructure and
measure whether it does what it should.

I started with my own work. At Companisto, a Berlin start-up investment platform, I reviewed
hundreds of start-ups and closed 23 financing rounds, 11 of them as lead. Along the way I
rebuilt our investment reviews with AI and helped colleagues across teams use it in their
work. Since 2026 I build these systems full time.

[erik-waldenmaier.de](https://erik-waldenmaier.de/) · [LinkedIn](https://www.linkedin.com/in/erik-waldenmaier/)

## Systems in use

These run on client documents or my own data, so the code stays private.

- **Quick DD** – the first review of a start-up, automated. Reads the pitch deck, extracts
  the claims and checks them against the commercial register, patent register,
  Bundesanzeiger, insolvency and sanctions lists, each finding with its source. Measured
  against gold labels, with a second model family as cross-check.
  [Example report](https://scan.dd-assistant.de/demo)
- **Buyer Q&A for sell-side M&A** – answers buyer questions from the data room with source
  citations; extracts financial figures to a fixed schema and reviews every answer before it
  is shown. MVP with an M&A advisory.
- **Context and approval system for my own work** – mail, calendar, tasks and accounts in
  one place, mapped to projects and people. It prepares replies, appointments and tasks;
  nothing goes out without my approval. In daily use since June 2026.
- **Lead research pipeline** – company research, fit and intent scoring with a quote for
  every rating, handover to HubSpot.

## New domains, end to end

To train the method I pick fields I had no background in and automate a complete research
workflow there: read into the literature, load the public data, build the pipeline, rent
compute when it gets too slow, train and evaluate models, and decide on criteria set in
advance what counts as a result. The point is the process, not a headline.

- **[Exoplanet search in TESS data](https://github.com/Nearik42/exoplanet-search-tess)** –
  astrophysics. One week from the first papers to a search of 1,050 stars; the main run went
  to a rented eight-core cloud server and took under two hours for well under one euro. Injection tests then showed what the first pipeline missed, and a vetting
  classifier was trained and rejected against a bar set beforehand. No planet confirmed;
  all of it documented.
- **[Antimicrobial peptides with ESM-2](https://github.com/Nearik42/amp-discovery-esm2)** –
  microbiology. Embeddings from a protein language model, a classifier trained and frozen on
  benchmarks, novelty and safety filters, structure prediction. No candidate has been tested
  in a lab, and the repository says so.
- **[ExoExplorer](https://github.com/Nearik42/exo-explorer)** – the public web app around the
  exoplanet work, running on my own server: [exo-explorer.com](https://www.exo-explorer.com)
- **[From First Agent to Production](https://github.com/Nearik42/AI-Agent-Setup-Guide)** –
  what I learned along the way, written up as a practical guide to AI agents for business
  teams (v2.0, December 2026).

What these projects taught me carries over to any business process: how to map an unfamiliar
workflow, where automation breaks, how to keep compute and cost under control, and how to tell
a real result from an artefact.

## How I work

- **Process first.** What goes in, what decision comes out, which steps need a person.
- **Agents write, I own the system.** Coding agents (Claude Code, Codex) write most of the
  code; requirements, architecture, data flows, tests and operations are mine, and a second
  model family reviews. That is why the contribution graph is high.
- **Measured before it goes live.** Golden sets, LLM judges, stop rules set in advance;
  negative results are written down.
- **Operated, not just built.** Own servers, rented compute for heavy jobs, memory limits,
  deploys with rollback, security updates.
- **Data stays where it belongs.** Financial and personal data on a local model or EU
  hosting.
