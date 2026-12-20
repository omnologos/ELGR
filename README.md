# Epistemic-Lineage-Grounded Reasoning (ELGR)

**Maurizio Morabito** · [ORCID 0009-0004-5497-6858](https://orcid.org/0009-0004-5497-6858) · Research proposal · 22 September 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25169424.svg)](https://doi.org/10.5281/zenodo.25169424)

A payment service fails. A team recommends a restart because it suspects a queue configuration error. New evidence rules out that error. **What happens to the recommendation?**

Its original justification has gone. The team has a reason to challenge the restart, but it still needs evidence to decide whether a restart would help for another reason. Meanwhile, independent telemetry still rules out certificate expiry.

ELGR proposes keeping a record of what supported each answer, why earlier answers were rejected and which decisions depend on them. A new finding can then guide a selective review. In this example, the next useful check concerns message integrity.

## Try the method

1. Open the [minimum prompt](docs/prompts/minimum.txt) or the [full prompt](docs/prompts/full.txt).
2. Replace `[current request]` with the input from the [payment incident](docs/examples/incident.md). Keep the comparison table separate.
3. Compare the response with each row. A correct diagnosis alone does not tell you whether the old recommendation is still active.

## Read the proposal

[**Epistemic-Lineage-Grounded Reasoning — Self-generated RAG, in time**](docs/paper/ELGR-2026-09-22.pdf) · 39 pages

Section 8 traces the incident. Sections 11.1 and 11.2 supply the prompts, reproduced here with typography and line breaks normalised. Section 11.3 covers invocation. The [web introduction](docs/index.html) and exercise are editorial guides. The dated manuscript is the reference text.

This release presents a proposed framework and an illustrative scenario. It contains no runtime, persistent store or measured performance results.

## Licence and citation

The manuscript and both prompts are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [licence notice](LICENSE) for scope and attribution.

Morabito, Maurizio (2026). *Epistemic-Lineage-Grounded Reasoning — Self-generated RAG, in time*. Manuscript dated 22 September 2026. Preprint, v0.1.0. [DOI: 10.5281/zenodo.25169424](https://doi.org/10.5281/zenodo.25169424). [ELGR repository](https://github.com/omnologos/ELGR/).

## Related research

[BBIM — Building Bridges Innovation Methodology](https://omnologos.github.io/BBIM/) · [Repository](https://github.com/omnologos/BBIM) · [Public prompts DOI](https://doi.org/10.5281/zenodo.25425206)

[NSOS — Novel Semantic Operating System](https://omnologos.github.io/NSOS/) · [Repository](https://github.com/omnologos/NSOS) · [Specification DOI](https://doi.org/10.5281/zenodo.25167410)

[Research portfolio](https://omnologos.github.io/)
