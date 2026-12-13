---
title: "Sanger Sequencing QC, Mott Quality Trimming, BLAST & Phylogenetic Trees"
date: 2026-12-15
slug: "sanger-sequencing-qc-mott-trimming-phylogeny-guide"
description: "Learn how to evaluate Sanger .ab1 chromatograms using Phred scores, apply Mott quality trimming, run NCBI BLAST, and build Neighbor-Joining phylogenetic trees in Cellulum Tools."
tags: ["Sanger Sequencing", "Bioinformatics", "Phylogenetics", "BLAST", "Cellulum Tools"]
category: "Bioinformatics Methods"
---

Sanger sequencing remains the gold standard for verifying cloned constructs, confirming CRISPR edits, and identifying microbial isolates (such as 16S rRNA or ITS amplicons). However, raw `.ab1` trace files almost always contain low-quality primer noise at the 5' end and signal decay at the 3' end.

This guide walks through the core math behind chromatogram quality control, automated trimming, and downstream phylogenetic analysis—with direct links to run each step in **[Cellulum Tools](https://tools.cellulum.in/)**.

---

## 1. Reading Sanger `.ab1` Chromatograms & Phred Quality Scores

Every base call in an `.ab1` capillary electrophoresis trace carries a **Phred quality score ($Q$)**, which is logarithmically linked to the base-calling error probability ($P$):

$$Q = -10 \log_{10}(P) \quad \Longleftrightarrow \quad P = 10^{-Q/10}$$

| Phred Score ($Q$) | Error Probability ($P$) | Base Call Accuracy | Bench Interpretation |
| :--- | :--- | :--- | :--- |
| **Q10** | 1 in 10 (10%) | 90% | Unreliable; typically dye blobs or 3' drop-off |
| **Q20** | 1 in 100 (1%) | 99% | Standard minimum cutoff for trimming |
| **Q30** | 1 in 1,000 (0.1%) | 99.9% | High-confidence sequencing read |

### What to Check Visually Before Exporting FASTA
* **5' primer and dye-blob noise:** The first 15–30 bp after the sequencing primer usually show broad, overlapping peaks.
* **Mixed or heterozygous peaks:** Two overlapping peaks at a single position indicate either a true heterozygote/SNP or a mixed PCR template.
* **3' signal decay:** Peak spacing widens and intensity drops past ~700–900 bp.

> **Try it live:** Upload `.ab1` files (or load the built-in sample) to inspect peak channels, adjust signal scaling, and trim ends in **[Cellulum Tools — Sanger QC & Chromatogram Viewer](https://tools.cellulum.in/?tool=sanger)**.

---

## 2. Automated Quality Trimming (Mott's Algorithm)

Manual trimming is slow for batch plates. **Mott's algorithm** finds the longest high-quality contiguous region by assigning each base $i$ a score relative to a chosen error cutoff $P_{\text{cutoff}}$ (e.g., $0.01$ for Q20):

$$S_i = P_{\text{cutoff}} - P_i = P_{\text{cutoff}} - 10^{-Q_i/10}$$

A running cumulative sum is tracked across the read; whenever the sum drops below zero, it resets to zero. The segment between the start of the highest-scoring run and its maximum peak becomes the trimmed high-quality sequence.

---

## 3. From Trimmed FASTA to BLAST, MSA & Phylogenetic Trees

Once trimmed, standard species identification or mutation verification follows a three-step pipeline:

1. **NCBI BLAST:** Query the trimmed sequence against `nt` or reference databases to pull top homologous accessions.
2. **Multiple Sequence Alignment (MSA):** Align your query against reference hits to inspect conserved motifs, SNPs, or indels. Using a dot-match (`.`) view makes point mutations stand out immediately against the consensus.
3. **Neighbor-Joining (NJ) Phylogeny:** Pairwise evolutionary distances are computed from the alignment to cluster sequences into a **phylogram** (branch lengths proportional to substitutions) or a **cladogram** (topology only).

> **Run the full pipeline:** Align multi-FASTA sequences, check conservation tracks, and export 300 DPI PNG/SVG trees in **[Cellulum Tools — Alignment & Phylogenetic Tree Builder](https://tools.cellulum.in/?tool=align)**.
