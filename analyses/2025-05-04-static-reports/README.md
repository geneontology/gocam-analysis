# Static GO-CAM Reports

- **Original contributor:** Chris Mungall
- **Original contribution date:** 2025-05-04
- **Additional artifacts added:** 2025-05-05
- **Original locations:** `reports/` and `project.Makefile` in `geneontology/gocam-py`
- **Migration date:** 2026-08-24
- **Status:** Historical output snapshot; unsupported

The `reports/` directory preserves the files from their final state before removal from
`gocam-py`. The accompanying `Makefile` is the final pre-removal `project.Makefile`, renamed so its
original `reports/` target paths continue to match this directory layout.

The Makefile depends on undocumented `linkml-store` setup. It is included only as historical
context and has not been run or verified in this repository.
