---
layout: post
title: "How to Solve Any lac Operon Merodiploid & Phage Lambda Switch Question in 60 Seconds"
date: 2026-11-27
categories: [Molecular Biology, CSIR NET Unit 3]
tags: [CSIR NET, lac operon, merodiploids, trp attenuation, phage lambda, gene regulation, Part C]
description: "Master E. coli lac operon merodiploid dominance rules, trpL attenuation hairpins, and Bacteriophage lambda OR1-OR3 switch logic for CSIR NET Life Sciences Part C."
--- 
Prokaryotic gene regulation is one of the most deterministic, high-scoring topics in **CSIR NET Life Sciences (Unit 3: Fundamental Processes)**. Once you internalize the exact cis-versus-trans dominance hierarchy for the *lac* operon and the operator-binding rules for Bacteriophage $\lambda$, you can solve 4-mark Part-C questions in under a minute without second-guessing.

--- 
## 1. The *lac* Operon Merodiploid Dominance Hierarchy

When analyzing partial diploid (merodiploid) *E. coli* strains carrying both a chromosomal copy and an $F'$ plasmid copy of the *lac* operon (grown in low glucose / high cAMP), **always evaluate each DNA strand separately** using this strict hierarchy:

$$P^- \text{ (cis-OFF)} \;>\; O^c \text{ (cis-ON)} \;>\; I^s \text{ (trans-OFF)} \;>\; I^{-d} \text{ (trans-ON)} \;>\; I^+ \text{ (trans-inducible)} \;>\; I^- \text{ (recessive)}$$

| Mutation | Action Type | Molecular Mechanism | Effect on Functional *lacZ* / *lacY* |
| :--- | :--- | :--- | :--- |
| **$P^-$** | **Cis-dominant** | RNA polymerase cannot bind promoter | Permanently **OFF** on that strand (overrides $O^c$!) |
| **$O^c$** | **Cis-dominant** | Operator cannot bind LacI repressor | Permanently **ON (Constitutive)** on that strand (escapes $I^s$!) |
| **$I^s$** | **Trans-dominant** | Super-repressor cannot bind allolactose | Locks all wild-type $O^+$ operators **OFF** (uninducible) |
| **$I^{-d}$** | **Trans-dominant** | Defective DNA-binding subunit poisons $I^+$ tetramers | **Constitutive (ON)** on all $O^+$ operators |
| **$I^+$ / $I^-$** | **Trans-acting** | Wild-type repressor vs. null repressor | $I^+$ is dominant over $I^-$ (restores normal inducibility) |

### Worked Part-C Mini-Example: Merodiploid Prediction
Predict the expression of functional $\beta$-galactosidase (LacZ) and permease (LacY) in the strain:
$$I^s\, P^+\, O^c\, Z^+\, Y^- \;/\; F'\, I^+\, P^+\, O^+\, Z^-\, Y^+$$

1. **Chromosomal strand ($P^+\, O^c\, Z^+\, Y^-$):** The cis-dominant $O^c$ operator cannot bind $I^s$. Because $P^+$ and $Z^+$ are intact, **LacZ is Constitutive (ON in both $-$ and $+$ lactose)**.
2. **$F'$ plasmid strand ($P^+\, O^+\, Z^-\, Y^+$):** The trans-acting super-repressor $I^s$ (encoded on the chromosome) diffuses over and locks permanently onto the wild-type $O^+$ operator. Therefore, **LacY is Uninducible (OFF in both $-$ and $+$ lactose)**.

> **Examiner Trap:** Never confuse $I^-$ (recessive loss-of-function) with $I^{-d}$ (trans-dominant negative-complementing tetramer poison), and always check for $P^-$ first—a dead promoter silences its entire strand even if $O^c$ is right next to it!

--- 
## 2. *trp* Operon Attenuation & Multiplicative Fold-Control

In *E. coli*, shifting from tryptophan-rich to tryptophan-free medium boosts *trpE* transcription by **$\sim 700\text{-fold}$** via two independent gates:
$$\text{Total Fold-Repression} = \text{TrpR Repression } (70\times) \times \text{trpL Attenuation } (10\times) = 700\times$$

The 162-nt *trpL* leader mRNA contains four complementary regions (1, 2, 3, 4) with two tandem Trp codons (`UGG–UGG`) in **Region 1**:

* **Low Tryptophan:** The ribosome **stalls on Region 1**, leaving Region 2 free to pair with Region 3 $\rightarrow$ **2:3 Anti-terminator hairpin $\rightarrow$ Transcription ON (Read-through)**.
* **High Tryptophan:** The ribosome reads smoothly into Region 2 and stops, masking Region 2 $\rightarrow$ **3:4 Intrinsic Terminator hairpin $\rightarrow$ Transcription OFF**.
* **No Translation (*trpL* AUG start codon mutated, or `UGG` $\to$ `UAG` stop):** With no ribosome covering Region 1, **1:2 pairs first**, leaving Region 3 free to pair with Region 4 $\rightarrow$ **3:4 Terminator $\rightarrow$ Constitutive OFF ("Super-Attenuation")**.

--- 
## 3. Bacteriophage $\lambda$ Lytic vs. Lysogenic Switch ($O_R1$–$O_R3$)

The $\lambda$ decision hinges on the opposite binding affinity hierarchies of **cI (lysogenic repressor)** and **Cro (lytic repressor)** across the three right operator sites ($O_R1$, $O_R2$, $O_R3$):

* **cI Repressor Affinity:** $O_R1 > O_R2 > O_R3$
  * At moderate $[cI]$: cI binds $O_R1$ and **cooperatively** loads onto $O_R2$ ($\Delta G_{\text{coop}} \approx -2.5\text{ kcal/mol}$), **blocking $P_R$ (shutting off Cro)** while **activating $P_{RM}$** (positive autoregulation).
  * At very high $[cI]$: cI fills $O_R3$, **repressing $P_{RM}$** (negative autoregulation).
* **Cro Affinity (Exact Reverse!):** $O_R3 > O_R2 \approx O_R1$
  * Cro binds **$O_R3$ first**, immediately shutting down $P_{RM}$ (preventing cI maintenance) and locking in the lytic cycle.

### Quick Plaque Phenotype Check
* **$\lambda\, cI^-$ on WT *E. coli*:** Clear plaques (obligate lytic).
* **WT $\lambda$ on $hflA^-$ ($ftsH^-$) host:** Very turbid plaques (protease missing $\to$ cII stabilizes $\to$ near-100% lysogeny).
* **$\lambda\, cII^-$ on $hflA^-$ host:** **Clear plaques** (epistasis—you cannot stabilize a deleted cII protein!).
* **$\lambda_{\text{vir}}$ ($O_L^-, O_R^-$) on a $\lambda$ lysogen:** **Clear plaques** (cis-dominant operator mutations escape prophage cI immunity, just like *lac* $O^c$ escapes $I^s$).

--- 
### Want 50 Complete Solved Part-C Problems in MolBio & Genetics?
This article is adapted from **Volume 02 (Units 3 & 8: Molecular Biology & Inheritance Biology)** of the **Cellulum CSIR NET Part-C Mastery Series**—featuring 50 exam-grade numericals, native Word equations, a 1-page tear-out formula sheet, and Top 12 Examiner Traps.

* **Explore the 9-Volume Series Bundle:** [cellulum.in/#bundles](https://cellulum.in/#bundles)
* **Instant Digital Download on Topmate:** [topmate.io/cellulum/2410801](https://topmate.io/cellulum/2410801)
