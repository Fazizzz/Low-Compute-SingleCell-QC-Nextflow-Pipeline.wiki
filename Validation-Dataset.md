# Validation Dataset

This pipeline was validated end-to-end on four public 10x Genomics 3' v3 samples sequenced on two distinct platforms. The combination exercises the chemistry detector across read profiles, demonstrates platform-agnostic pseudoalignment, and reproduces a published depletion signal as a positive control.

## Samples at a glance

| Accession | Platform | Approx. cells | Reads | Compressed fastq | Role |
|---|---|---|---|---|---|
| [SRR21064278](https://www.ncbi.nlm.nih.gov/sra/?term=SRR21064278) | Element AVITI | ~1,000 | 63 M | 4.3 GB | Small-sample stress test (doublet detection on low UMI counts) |
| [SRR21064279](https://www.ncbi.nlm.nih.gov/sra/?term=SRR21064279) | Element AVITI | ~10,000 | 522 M | 36 GB | Large-sample throughput validation |
| [SRR33398036](https://www.ncbi.nlm.nih.gov/sra/?term=SRR33398036) | Illumina NextSeq 2000 | ~13,000 | 310 M | 21 GB | scCLEAN / Jumpcode depleted, treated arm |
| [SRR33398039](https://www.ncbi.nlm.nih.gov/sra/?term=SRR33398039) | Illumina NextSeq 2000 | ~13,000 | 310 M | 21 GB | Matched untreated control |

All four samples use 10x 3' v3 chemistry, so the same barcode-and-UMI layout is exercised. Only the sequencing platform (and one experimental treatment) varies.

## Why these four

### Multi-platform validation: AVITI + Illumina

The two AVITI samples (SRR21064278, SRR21064279) and the two Illumina samples (SRR33398036, SRR33398039) share chemistry but differ in read-length and base-quality profiles. The pipeline's chemistry auto-detect, FASTP filtering, and kallisto pseudoalignment must produce comparable count matrices regardless of which instrument was used. The comparison page demonstrates that both platforms reach ~80 percent pseudoalignment in full mode without any platform-specific tuning.

The AVITI samples (SRR21064278 / SRR21064279) come from Element Biosciences' public release accompanying the platform's initial single-cell demonstrations. NCBI SRA tagged them as NextSeq 2000 at submission because Element AVITI was not yet an available instrument option in the SRA submission form; the underlying library and sequencer are Element AVITI per the original release.

### scCLEAN / Jumpcode pseudo-experiment: SRR33398036 vs SRR33398039

These two samples are the treated / control pair from:

> Yu, L., Wang, X., Mu, Q., Tam, S. S. T., et al. (2024). *A CRISPR/Cas9-based enhancement of high-throughput single-cell transcriptomics.* (scCLEAN).

scCLEAN uses CRISPR/Cas9 to deplete high-abundance ribosomal and mitochondrial transcripts before sequencing, freeing read budget for biologically informative genes. Running the matched pair through the pipeline lets us check that:

1. The depleted sample (SRR33398036) shows a **higher pseudoalignment rate** than control (84.1 percent vs 80.9 percent). With fewer ribosomal reads taking up alignment slots, more of the surviving reads land on cDNA.
2. The depleted sample shows a **dramatically lower mitochondrial fraction** (median 0.02 percent vs 5.1 percent). This is the headline scCLEAN effect; reproducing it confirms the pipeline's MT fraction calculation matches what the depletion kit was designed to alter.

Reproducing this published effect with no kit-specific code or tuning is the strongest evidence that the pipeline measures what users expect it to measure.

### Why this matters as a perturbation analogue

Beyond validating the depletion signal itself, the scCLEAN pair is structurally similar to a [Perturb-seq](https://en.wikipedia.org/wiki/Perturb-seq) experiment: a controlled CRISPR-Cas9 perturbation applied to one arm, with a matched untreated arm sequenced under the same chemistry and library prep. If the pipeline can detect a CRISPR-driven transcript depletion (mitochondrial reads cut by ~240x in this case) at the QC layer, then biological perturbations of comparable magnitude (Perturb-seq gene knockouts, knockdowns, or activations) should in principle also be visible at the same level. The scCLEAN samples are therefore not only a depletion-kit validation; they are a positive control that the QC layer is sensitive enough to catch the kind of differential signal that downstream Perturb-seq analyses rely on.

This pipeline does not itself perform perturbation-level statistics (differential expression, MOI estimation, sgRNA assignment, etc.); those remain downstream of the count matrices the pipeline emits. But producing trustworthy per-cell counts and QC metrics from a CRISPR-perturbed library is the prerequisite for any of that downstream work.

### Small vs large samples

SRR21064278 (~1K cells) and SRR21064279 (~10K cells) provide two scale points within the same platform. The small sample stresses the doublet-detection model (Scrublet's k-nearest-neighbour approach has higher variance at low UMI counts) and the cell-calling knee detector. The large sample stresses kallisto bus throughput and bustools sort memory.

## File layout and where to find more

For each sample the pipeline writes a self-contained HTML report plus structured JSON / CSV. The HTML reports are checked into the main repo:

- Quick mode: `results-with-cDNA-onlyAlignments/<sample>/<sample>_report.html`
- Full mode: `results-with-splicedAlignments/<sample>/<sample>_report.html`
- Group views: `results-with-*/group_report.html`

The example MTX matrix (`results-with-cDNA-onlyAlignments/SRR21064278/filtered_matrix/`) shows the Cell Ranger style barcodes / features / matrix layout that downstream scanpy or Seurat users will receive.

## Sample-level read statistics (from the validation runs)

| Sample | Reads processed | Q30 rate (before filter) | Duplication rate |
|---|---|---|---|
| SRR21064278 | 63,402,276 | 95.8% | 4.0% |
| SRR21064279 | 522,070,607 | 95.6% | 5.4% |
| SRR33398036 | 310,000,000 | 91.2% | 11.4% |
| SRR33398039 | 310,000,000 | 91.1% | 10.8% |

The AVITI samples come out of the sequencer at higher base quality and lower duplication than the Illumina NextSeq 2000 samples; this is consistent with the platform vendors' published quality claims and is a useful sanity check on the FASTP step.

See [Quick vs Full Mode Comparison](Quick-vs-Full-Comparison) for the alignment, cell calling, and doublet metrics in detail.
