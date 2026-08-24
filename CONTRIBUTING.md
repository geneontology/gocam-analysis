# Contributing

This repository is intended for one-off and exploratory GO-CAM analyses. Contributions may be
untested, not reproducible, or unmaintained.

Create one directory per analysis under `analyses/`. Name it `YYYY-MM-DD-short-name`, using the
analysis's original contribution date and lowercase words separated by hyphens.

Include enough context for a future reader to understand the work:

- Original author and contribution date
- Question or purpose
- Input source and access date, or a note that the date was not recorded
- Analysis code or notebook
- Resulting artifacts or links, when applicable
- Any dependency or execution notes you consider useful

Each analysis may declare its own dependencies using whatever files are appropriate. Do not add
shared dependency configuration at the repository root.

Work that needs to run regularly or be integrated into production systems does not belong here.
Talk to other GO developers if you are unsure where such work should live.
