下面这版我按**“自组织 / 临界性 / 金融市场波动”资料仓库**来写，适合你后面持续收集论文、代码、笔记和复现项目。

你可以直接复制成 `README.md`。

````markdown
# Self-Organized Finance
> A curated research repository on self-organization, criticality, cascades, and endogenous volatility in financial markets.

---

## Overview

This repository collects papers, notes, datasets, code, and replication ideas around:

- self-organization in financial markets
- self-organized criticality (SOC)
- near-criticality / quasi-criticality
- endogenous volatility
- cascade dynamics
- crash risk and co-movement
- bubbles, herding, and positive feedback
- Hawkes processes and reflexivity
- agent-based and order-book models

The main goal is to build a structured research base for understanding:

1. whether financial markets exhibit self-organized or near-critical behavior  
2. how endogenous feedback amplifies volatility  
3. why crashes often look avalanche-like  
4. whether similar mechanisms also exist on the upside through bubbles and positive feedback  

This repo is intended as a long-term knowledge base rather than a single project.

---

## Research Questions

This repository is organized around a few core questions:

### 1. Detection
Can we detect avalanche, cascade, branching, or near-critical behavior in real market data?

### 2. Mechanism
What mechanisms generate clustered volatility, fat tails, co-movement, jumps, and crash cascades?

### 3. Measurement
Can endogenous feedback or criticality be measured with practical indicators?

### 4. Prediction
Can these indicators help diagnose fragility, regime shifts, or crash risk earlier than standard volatility models?

### 5. Symmetry vs asymmetry
Why is the literature more focused on downside cascades than upside cascades?
How should bubbles and positive feedback be linked to the same framework?

---

## Scope

This repo focuses mainly on:

- equities
- index futures
- high-frequency data
- cross-sectional co-movement
- crash cascades
- volatility clustering
- agent-based simulations
- order-book dynamics
- Hawkes / self-exciting processes

Possible later extensions:

- crypto markets
- FX markets
- options-implied risk
- network contagion across assets
- market microstructure stress indicators

---

## Repository Structure

```text
self-organized-finance/
├─ README.md
├─ papers/
│  ├─ empirical/
│  ├─ models/
│  ├─ hawkes/
│  ├─ bubbles/
│  ├─ critiques/
│  └─ surveys/
├─ notes/
│  ├─ paper-notes/
│  ├─ concepts/
│  ├─ questions/
│  └─ reading-map/
├─ code/
│  ├─ data-processing/
│  ├─ avalanche-detection/
│  ├─ hawkes-estimation/
│  ├─ agent-based-models/
│  ├─ order-book-models/
│  └─ replication/
├─ data/
│  ├─ raw/
│  ├─ processed/
│  └─ external-links/
├─ figures/
├─ references/
│  ├─ bibliography.bib
│  └─ taxonomy.md
└─ todo.md
````

---

## Suggested Taxonomy

To keep the repository clean, papers and code can be tagged by theme.

### Paper tags

* `SOC`
* `near-criticality`
* `quasi-criticality`
* `endogeneity`
* `volatility-clustering`
* `fat-tails`
* `crash-cascade`
* `bubble`
* `positive-feedback`
* `hawkes`
* `agent-based`
* `order-book`
* `market-microstructure`
* `empirical`
* `theory`
* `critique`
* `survey`

### Code tags

* `replication`
* `simulation`
* `estimation`
* `visualization`
* `high-frequency`
* `event-detection`
* `network-analysis`

---

## What to Collect Here

This repository is designed to hold four kinds of material:

### 1. Papers

Academic papers, surveys, working papers, and classic references.

### 2. Notes

Your summaries, critiques, comparisons, and open questions.

### 3. Code

Replication code, estimators, simulation code, and data-processing pipelines.

### 4. Research maps

Structured reading lists, topic maps, timelines, and concept graphs.

---

## Paper List

Below is a starter structure. You can gradually turn this into a curated bibliography.

### A. Empirical evidence

* avalanche-style activity in real markets
* synchronous drawdowns / cascade events
* empirical tests of criticality or near-criticality
* volatility clustering and endogenous amplification

### B. Mechanism models

* agent-based models
* imitation / herding models
* percolation-style models
* self-organized lattice models
* order-book models with endogenous instability

### C. Hawkes / reflexivity / endogeneity

* branching ratio estimation
* self-exciting event models
* endogenous vs exogenous volatility decomposition
* flash crash and near-critical regimes

### D. Bubble / upside dynamics

* positive feedback trading
* super-exponential growth
* bubble formation and termination
* upside jumps and speculative cascades

### E. Critiques and counterarguments

* arguments against strict criticality
* statistical pitfalls in power-law claims
* identification problems
* alternative explanations for stylized facts

### F. Surveys

* literature reviews
* methodological surveys
* conceptual overviews linking finance and critical phenomena

---

## Code Collection Plan

This repo should eventually include code for at least the following tasks:

### 1. Avalanche / cascade detection

* threshold-based event extraction
* synchronized drop detection
* cluster size / duration statistics
* waiting-time distributions

### 2. Hawkes estimation

* univariate Hawkes
* multivariate Hawkes
* branching ratio estimation
* endogenous intensity tracking

### 3. Agent-based simulation

* herding models
* imitation-driven volatility models
* percolation / lattice dynamics
* critical regime emergence

### 4. Order-book dynamics

* simple LOB simulators
* liquidity shock propagation
* market order imbalance cascades
* volatility and impact feedback loops

### 5. Diagnostics

* power-law fitting
* tail estimation
* volatility clustering metrics
* regime segmentation
* stress visualization

---

## Note Template for Each Paper

A consistent template makes the repository much more useful.

```markdown
# Paper Title

## Basic Info
- Authors:
- Year:
- Venue:
- Link:
- Tags:

## Core Question
What is this paper trying to explain?

## Main Claim
What does the paper conclude?

## Method
- empirical / theoretical / simulation / Hawkes / ABM / order book
- dataset
- estimation or model structure

## Relevance
Why does this matter for self-organization and market volatility?

## Strengths
- ...

## Weaknesses
- ...

## Key Figures / Equations
- ...

## Open Questions
- ...

## My Take
- ...
```

---

## Code Template for Each Project

```markdown
# Project Name

## Goal
What does this code implement or reproduce?

## Type
- replication
- estimator
- simulator
- visualization
- utility

## Inputs
- data source
- format
- frequency

## Outputs
- figures
- parameters
- event labels
- metrics

## Dependencies
- Python / R / Julia / C++
- required libraries

## Status
- not started
- in progress
- reproducible
- needs cleanup

## Notes
- ...
```

---

## Current Focus

Initial focus of this repository:

* self-organized criticality in financial markets
* near-critical and quasi-critical interpretations
* volatility clustering as endogenous feedback
* downside cascades vs upside bubble dynamics
* Hawkes-based measurement of endogeneity

---

## Planned Reading Path

A practical reading order may look like this:

### Stage 1 — Surveys and big picture

Start with broad review papers and conceptual overviews.

### Stage 2 — Empirical detection

Read papers claiming avalanche, power-law, cascade, or critical signatures in real data.

### Stage 3 — Mechanism models

Study how imitation, herding, percolation, and ABM frameworks generate stylized facts.

### Stage 4 — Modern measurement

Focus on Hawkes, branching ratio, reflexivity, and endogenous volatility decomposition.

### Stage 5 — Critiques

Read papers challenging strict criticality claims and examine identification issues.

### Stage 6 — Upside dynamics

Connect bubble formation and positive feedback to the same self-organization framework.

---

## Design Principles

This repo follows a few principles:

* **structure first**: everything should be categorized clearly
* **replication-oriented**: theory should be linked to code when possible
* **claim-aware**: distinguish evidence, interpretation, and speculation
* **symmetry-aware**: study both downside crashes and upside bubbles
* **long-term usable**: notes should remain readable months later

---

## Contribution Style

When adding a new paper or code project, try to include:

* one-sentence summary
* key question
* method type
* relevance to self-organization or endogenous volatility
* your confidence level in the claim
* whether it is supportive, neutral, or critical

---

## Open Problems

Some research directions this repository aims to track:

* Is financial criticality persistent or episodic?
* Are branching-ratio-like metrics useful out of sample?
* Can crash cascades and bubble build-ups be unified under one framework?
* What is the best bridge between SOC language and practical market risk models?
* Which results survive after rigorous statistical correction?
* How much of excess volatility is endogenous?

---

## Status

This repository is currently in an early curation phase.

Planned next steps:

* [ ] build a core bibliography
* [ ] add annotated paper notes
* [ ] add a first Hawkes estimation module
* [ ] add avalanche detection utilities
* [ ] add a reading map
* [ ] create a reproducible replication checklist

---

## Disclaimer

This repository is for research and educational purposes.
It does not constitute investment advice.

---

## License

Choose one depending on your use case:

* `MIT` for open code reuse
* `Apache-2.0` if you want explicit patent language
* `CC BY 4.0` for notes / text-heavy content
* mixed licensing if code and notes are separated

---

## Contact / Maintainer

Maintained by: `your-name`

If you are building a related dataset, estimator, or replication project, feel free to open an issue or PR.

```



