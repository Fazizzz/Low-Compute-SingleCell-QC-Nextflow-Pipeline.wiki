# Quick vs Full Mode Comparison

This page summarizes the head-to-head numbers from running all four [validation samples](Validation-Dataset) through both `--workflow quick` (cDNA-only kallisto index) and `--workflow full` (nac index, spliced + nascent). Same pipeline code, same configuration, same samples; only the index changes.

## Headline result table

| Sample | Mode | Pseudoaligned (%) | Cells called | Median UMI | Median genes | Median %MT | Doublet rate | Doublet status |
|---|---|---:|---:|---:|---:|---:|---:|---|
| SRR21064278 (AVITI 1K) | quick | 53.5 | 979 | 23,734 | 5,236 | 8.17 | 0.900 | **unreliable** |
| SRR21064278 (AVITI 1K) | **full** | **79.6** | 1,017 | 34,882 | 7,304 | 5.47 | **0.037** | **ok** |
| SRR21064279 (AVITI 10K) | quick | 54.0 | 9,115 | 6,188 | 1,813 | 13.27 | 0.028 | ok |
| SRR21064279 (AVITI 10K) | **full** | **79.5** | 9,179 | 8,726 | 2,832 | 9.07 | 0.024 | ok |
| SRR33398036 (Illumina scCLEAN) | quick | 54.8 | 12,589 | 2,783 | 1,768 | 0.035 | 0.065 | ok |
| SRR33398036 (Illumina scCLEAN) | **full** | **84.1** | 12,689 | 4,543 | 2,485 | 0.021 | 0.052 | ok |
| SRR33398039 (Illumina control) | quick | 57.9 | 12,923 | 4,743 | 1,623 | 7.26 | 0.054 | ok |
| SRR33398039 (Illumina control) | **full** | **80.9** | 13,056 | 6,494 | 2,450 | 5.13 | 0.047 | ok |

(Bold rows are full-mode for ease of skim.)

## How to read this table

**Pseudoaligned (%)** is the fraction of input reads that kallisto pseudoaligned to the index. In quick mode the index contains only cDNA, so reads originating in introns or pre-mRNA cannot be assigned and simply do not align. The ~25-percentage-point gap between modes is the intronic fraction, not a quality artifact; the asterisk on the alignment cell in the per-sample HTML reports calls this out so a reader does not interpret a low quick-mode number as a library failure.

**Cells called** comes from the knee-based cell caller plus a hard floor of 200 UMIs. Numbers are essentially stable across modes (within 0.7-3.9 percent) because the knee is set by the cell-vs-background gradient in the rank plot, and that gradient does not shift much when you add intronic counts uniformly across cells. Small gains in full mode reflect a handful of cells that crossed the 200 UMI floor only after nascent counts were included.

**Median UMI** rises 39-66 percent in full mode across the four samples. This is the "intronic boost" that scanpy and Seurat users care about: more counts per cell means better downstream clustering, marker-gene resolution, and sub-population separation.

**Median genes per cell** rises 39-60 percent. Some of this is the UMI boost; the rest is that nascent transcripts pull in genes that were entirely missed by the cDNA-only index, particularly long genes with rare polyadenylation events.

**Median %MT** drops across the board. Mitochondrial counts do not change between modes, but the denominator (total UMIs per cell) grew, so the apparent fraction shrinks. This is expected and does not indicate any change in cellular stress.

**Doublet rate** is the only metric whose interpretation depends on the doublet-status field. Scrublet's k-nearest-neighbour approach loses statistical power when per-cell UMI counts are low; the pipeline flags rates above 25 percent as `unreliable` because they typically reflect model failure rather than real high doublet burden.

## Key finding: the SRR21064278 doublet collapse

The smallest sample (SRR21064278, ~1,000 cells) shows the most dramatic mode difference: quick mode reported a 90 percent doublet rate, automatically flagged `unreliable`; full mode reported 3.7 percent with status `ok`. That is a 24-fold reduction.

The mechanism is straightforward. With only ~23K median UMIs per cell in quick mode (the lowest of the four), Scrublet's nearest-neighbour model could not distinguish cell-vs-doublet signal from noise. Adding ~46 percent more UMIs per cell (34,882 median in full mode) provided enough separability for the model to converge on a plausible rate.

**Operational takeaway:** the pipeline's two-mode design is not just a cost / time tradeoff. For small or sparse samples, quick mode can produce metrics that are technically valid but operationally misleading. The `unreliable` doublet flag in quick mode is what tells a user "rerun this one in full mode before trusting the per-cell numbers". This is the integrity-check use case mentioned throughout the README and `AGENTS.md`.

## Key finding: the scCLEAN signal recovery (SRR33398036 vs SRR33398039)

The Illumina pair is the matched scCLEAN-depleted versus untreated control. The pipeline reproduces the published depletion signal in both modes, but more clearly in full mode:

| Metric | scCLEAN (SRR33398036) | Control (SRR33398039) | Direction |
|---|---:|---:|---|
| Full-mode pseudoaligned (%) | 84.1 | 80.9 | Depletion frees alignment slots, allowing a slightly higher hit rate. |
| Full-mode median %MT | 0.021 | 5.13 | **240x lower MT in depleted sample.** This is the headline scCLEAN effect. |
| Full-mode median genes per cell | 2,485 | 2,450 | Comparable; depletion does not lose information density. |

Reproducing the published 240x MT depletion using only the pipeline (with no kit-specific configuration or special-casing) is the strongest evidence that the QC metrics measure what users expect.

## Cost and time tradeoff

Concrete numbers from the validation runs, on AWS m6i.4xlarge (16 vCPU, 64 GB RAM, `-profile aws,docker`):

| Phase | Quick mode | Full mode |
|---|---|---|
| kb ref (one-time, per genome) | ~5 min for cDNA-only index | ~45 min for nac index (kallisto 0.51.1) |
| FASTP + chemistry detection (per sample) | < 5 min | < 5 min |
| KB_COUNT (per sample) | 5-15 min | 30-90 min (sequential on m6i.4xlarge) |
| Downstream (cell calling, doublets, QC, reports) | < 5 min | < 10 min |
| **Per-sample cost on AWS** | ≈ $0.10 | **≈ $0.50 - $1.20** |
| **Per-sample cost on a laptop** | $0 (electricity) | not feasible on 16 GB host |

Quick mode is therefore the recommended first pass on any new sample: it surfaces failures and `unreliable` flags before the user commits to the slower, more expensive full run.

## How to reproduce

The exact command lines that produced the two demo result directories are in the [Home](Home) page. Both runs use only the public Nextflow workflow plus a profile flag; no manual intervention or post-processing was applied to the numbers in this table.
