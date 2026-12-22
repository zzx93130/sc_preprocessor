# SRA-to-Cell Ranger preprocessing

**`sra-cellranger` is a skill for turning public GEO/SRA sequencing runs into Cell Ranger results that can be audited and reproduced.** It helps map runs to biological samples, stage FASTQs with the correct read roles, select the appropriate pipeline, and verify results and raw-read archives.

## What the skill helps with

- **Keep sample grouping and read roles explicit.** Combine runs from the same sample, check barcode and cDNA read layout, and resolve ambiguous read assignments before counting.
- **Choose the pipeline for the assay.** Use Cell Ranger for single-cell or single-nucleus RNA, Cell Ranger ATAC for standalone ATAC, or Cell Ranger ARC for matched Multiome gene expression and chromatin accessibility libraries.
- **Recover long runs.** The Windows Docker deployment tracks stage checkpoints and can overlap one download with one sample's preprocessing lifecycle.
- **Preserve evidence.** Keep expression matrices, QC reports, logs, optional RNA velocity loom files, and original FASTQ archives with verification records. ATAC and Multiome outputs include fragments and their indexes.

## Sample archives

Each sample has its own directory under `archive/<project>/<sample>/`.
The project defaults to `default`. For example, open
`archive/default/GSM_EXAMPLE/results/outs/` for matrices and QC.
The same sample directory holds `archives/` for FASTQs and checksums,
`logs/`, `repro/`, and `loom/` when generated.
See the [archive layout and NAS copy rules](skills/sra-cellranger/SKILL.md#archive-layout)
for the queue and standalone tools.

## Local dashboard

After starting the Windows service, open [the local dashboard](http://127.0.0.1:9123). It shows each sample's current stage and recent logs, with controls to pause or resume the queue and retry failed samples.

```text
Example queue view with illustrative sample names

Sample      Status   Stage
sample-a    Active   Cell Ranger
sample-b    Active   Downloading
sample-c    Done     Archive verified
```

## Getting started

1. Read the [skill](skills/sra-cellranger/SKILL.md) and use it with a GEO series accession, an SRA run table, or compatible local FASTQs.
2. Follow the [Windows deployment guide](docs/WINDOWS-DEPLOYMENT.md) for the monitored Docker workflow.
3. Run one representative sample and review its read layout, chemistry, QC and archived outputs before submitting the full study.

## Technology label (RNA / snRNA / ATAC / Multiome)

Each queue sample carries a `tech` label that selects the count tool:
`rna` (default) and `snrna` use `cellranger count`, `atac` uses
`cellranger-atac count`, `multiome` uses `cellranger-arc count`. Set it with
`metadata.tech` in `config.yaml` or a `tech` column in `SraRunTable.csv`;
ATAC runs are also recognised from `Assay Type`. Pair separate Multiome GSMs
with `metadata.multiome_pairs`. ATAC and Multiome need `paths.cellranger_atac_dir`
/ `paths.cellranger_arc_dir` and `paths.atac_reference_dir`. Details:
[skill](skills/sra-cellranger/SKILL.md). The ATAC/Multiome path is covered by
mock-tool tests only; validate one real sample first.

## Verification scope

The Python regression tests exercise queue scheduling, recovery, input handling
and download fallback without running a real sequencing batch. New installer
checks are isolated/mocked: they do not prove an end-to-end installation on every
Windows machine. Run one small, representative sample and audit its outputs on
the colleague's computer before submitting the full study.
