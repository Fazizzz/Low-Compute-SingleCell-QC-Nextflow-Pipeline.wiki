# scq Wiki

Welcome to the wiki for **scq: SingleCell Quick QC** (main repo: [Low-Compute-SingleCell-QC-Nextflow-Pipeline](https://github.com/Fazizzz/Low-Compute-SingleCell-QC-Nextflow-Pipeline)). This wiki documents the validation work that backs the pipeline's design claims and lets you reproduce or extend the results without running anything yourself.

## What you will find here

- **[Validation Dataset](Validation-Dataset)** - The four public scRNA-seq samples used to validate the pipeline, where they came from, and why each one was chosen. Covers the multi-platform aspect (Element AVITI vs. Illumina NextSeq 2000) and the scCLEAN (Jumpcode) pseudo-experiment.
- **[Quick vs Full Mode Comparison](Quick-vs-Full-Comparison)** - Side by side numbers for the two pipeline modes across all four samples. Includes the headline finding (a low-UMI AVITI sample's doublet rate collapses from a flagged 90 percent in quick mode to a realistic 3.7 percent in full mode), and the cost / time tradeoff that motivates having two modes in the first place.

The pre-rendered HTML reports for both modes are also browsable directly in the main repo under `results-with-cDNA-onlyAlignments/` (quick) and `results-with-splicedAlignments/` (full). The wiki tables here summarize what those reports show.

## Quick mental model

| | Quick mode | Full mode |
|---|---|---|
| Index | cDNA only, ~1 GB | nac (spliced + nascent), ~7 GB |
| Reads captured | ~50-60 percent | ~80-85 percent |
| Memory | 16 GB host | 32 GB minimum, 64 GB recommended |
| Use case | Integrity check, doublet/MT triage, cost prediction | Cell Ranger comparable count matrices for scanpy / Seurat |

## Reproducing these results

Both modes were executed via the public Nextflow workflow with no edits to scripts or configuration beyond the resource profile. Exact commands:

```bash
# Quick mode (laptop)
nextflow run main.nf -profile local \
    --samplesheet test/samplesheet_r2.csv \
    --workflow quick \
    --prebuilt_index <cdna_index> --t2g <t2g>

# Full mode (AWS m6i.4xlarge)
nextflow run main.nf -profile aws,docker \
    --samplesheet test/samplesheet_r2.csv \
    --workflow full \
    --prebuilt_index <nac_index> --t2g <t2g_nac> \
    --cdna_t2c <cdna_t2c> --nascent_t2c <nascent_t2c> \
    --run_celltypist --celltypist_model_path Immune_All_Low.pkl
```

See the main repo `README.md` for the four-step install and `AGENTS.md` for autonomous-run guidance.
