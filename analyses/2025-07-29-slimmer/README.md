# GO-CAM Slimmer Analysis

- **Original contributor:** Chris Mungall
- **Original contribution date:** 2025-07-29
- **Original location:** `notebooks/slimmer/Slimmer.ipynb` in `geneontology/gocam-py`
- **Migration date:** 2026-08-24
- **Status:** Historical one-off analysis; minimally updated and unsupported

## Purpose

Map GO-CAM biological-process closures to a GO slim, then visualize model counts and GO-slim term
co-occurrence.

## Inputs

The notebook fetches models from the live Minerva service and obtains GO data through OAK using
`sqlite:obo:go`. The input access date was not recorded in the original notebook.

## Setup

From this directory, create an isolated environment and launch JupyterLab:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab Slimmer.ipynb
```

Installation and execution require network access. The notebook fetches live GO-CAM and ontology
data, so rerunning it may produce different results from the embedded outputs.

The notebook itself contains the analysis code and embedded result artifacts.
