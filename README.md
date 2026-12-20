# CeOx-Pt-SnO2-SMO-GS

Archive for synthesis, characterization, and gas-sensing results from metal-oxide sensor samples, including work investigating CO-related degradation effects.

## Repository structure

```text
data/
  raw/
    images/                 Original sample and instrument images
    response-traces/        Unmodified sensor-response traces and exports
    instrument-exports/     Other original instrument output files
  processed/
    response-tables/        Cleaned, documented response data
    figures/                Figures derived from archived data
  analysis/
    scripts/                Analysis scripts and notebooks
experiments/
  samples/                  Sample records and sample-specific notes
  synthesis/
    methods/                Synthesis procedures
    specifications/         Target composition and material specifications
    batches/                Batch-level preparation records
  gas-sensing/
    protocols/              Measurement setup and test protocols
    runs/                    Run logs and links to source data
  characterization/
    methods/                Characterization procedures and instrument settings
    runs/                    Characterization logs and links to source data
literature/
  reviews/                  Literature summaries and review notes
  references/               Citation library and reference metadata
mechanisms/
  hypotheses/               Proposed sensing/degradation mechanisms
  evidence/                 Observations and literature evidence by mechanism
future-work/
  method-changes/           Proposed or adopted changes to methods
  proposed-experiments/     Experiments to test future questions
 templates/                 Reusable sample and measurement templates
```

## Archiving conventions

- Give each sample a stable, unique ID (for example, `GS-YYYYMMDD-001`) and use it in sample records, image names, run logs, and data filenames.
- Keep original instrument files and images in `data/raw/`; do not overwrite or silently edit them. Put cleaned or transformed data in `data/processed/` and keep analysis scripts in `data/analysis/scripts/`.
- Name files with sample ID, run/date, and content, such as `GS-20260115-001_run-01_response.csv` or `GS-20260115-001_sem_surface.tif`. Use ISO dates (`YYYY-MM-DD`) in records and timestamps with timezone where available.
- For every measurement, record the protocol, instrument/settings, gas conditions, sample ID, and source-file path. Define the response metric and its calculation explicitly; do not assume a convention such as `Ra/Rg` or `Rg/Ra`.
- Record synthesis changes and deviations in the batch record, and distinguish planned conditions from measured results. Link mechanism claims to the data or references supporting them.
- Store citations and bibliographic metadata in `literature/references/`; check publisher and repository terms before adding full-text PDFs.
- Use Git LFS or an approved external archive for large binary files when appropriate, and retain a stable link or manifest in this repository.

Start new records from `templates/sample-record.md` and `templates/gas-sensor-response.csv`. Keep the templates unchanged; copy them into the relevant experiment folder for each sample or run.