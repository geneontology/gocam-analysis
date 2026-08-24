# gocam-analysis

A collection of one-off and exploratory analyses of Gene Ontology Causal Activity Model
(GO-CAM) data.

Analyses in this repository may be untested, not reproducible, or unmaintained. Work that needs
to run regularly or be integrated into production systems belongs elsewhere. Talk to other GO
developers if you are unsure where such work should live.

## Organization

Each analysis has an independent directory under `analyses/` named
`YYYY-MM-DD-short-name`. The date is the analysis's original contribution date. Each analysis is
responsible for documenting any dependencies or execution instructions its contributor finds
useful; this repository does not impose a shared Python environment.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the lightweight contribution guidelines.

## Analyses

- [2025-05-04-static-reports](analyses/2025-05-04-static-reports/) — Historical GO-CAM report
  outputs and their original Make targets
- [2025-07-29-slimmer](analyses/2025-07-29-slimmer/) — GO-slim distribution and co-occurrence
  analysis for GO-CAM models
