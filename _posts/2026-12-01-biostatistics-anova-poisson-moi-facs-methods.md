---
layout: post
title: "CSIR NET Biostatistics & Cytometry: One-Way ANOVA, Poisson MOI & FACS Quadrant Guide"
date: 2026-12-01
categories: [Methods in Biology, CSIR NET Unit 13]
tags: [CSIR NET, biostatistics, ANOVA, Poisson MOI, FACS, flow cytometry, Annexin V, Part C]
description: "Master One-Way ANOVA F-ratio math, non-parametric test equivalents, Poisson Multiplicity of Infection (MOI), and FACS Annexin V/PI & Cell Cycle histograms for CSIR NET Unit 13."
--- 
**Unit 13 (Methods in Biology)** is a goldmine of guaranteed Part-C marks because the math is compact and the experimental logic repeats every cycle. Here are the three highest-yield quantitative and cytometry frameworks you need for exam day.

--- 
## 1. One-Way ANOVA ($F$-Ratio) & Non-Parametric Test Twins

When comparing $k$ independent treatment groups across $N$ total observations, **never** divide raw Sum of Squares ($SS$) directly—always divide by degrees of freedom ($df$) first to obtain Mean Squares ($MS$):

$$df_{\text{between}} = k - 1 \qquad | \qquad df_{\text{within}} = N - k$$
$$F = \frac{MS_{\text{between}}}{MS_{\text{within}}} = \frac{SS_{\text{between}} / (k - 1)}{SS_{\text{within}} / (N - k)}$$

### Worked Mini-Example
A study tests $k = 4$ drugs on $n = 10$ mice per group ($N = 40$), yielding $SS_{\text{between}} = 240$ and $SS_{\text{within}} = 360$:
$$MS_{\text{between}} = \frac{240}{4 - 1} = 80.0 \qquad | \qquad MS_{\text{within}} = \frac{360}{40 - 4} = 10.0 \qquad \implies \qquad F = \frac{80.0}{10.0} = \mathbf{8.00}$$

### Parametric vs. Non-Parametric Matching Table
| Experimental Design | Parametric Test (Normal) | Non-Parametric Equivalent (Skewed/Rank) |
| :--- | :--- | :--- |
| **2 Independent Groups** | Unpaired Student's $t$-test | **Mann–Whitney $U$ test** |
| **2 Paired / Matched Groups** | Paired Student's $t$-test | **Wilcoxon Signed-Rank test** |
| **$\ge 3$ Independent Groups** | **One-Way ANOVA ($F$-test)** | **Kruskal–Wallis $H$ test** |
| **Linear Association** | Pearson's $r$ ($R^2 = r^2$) | **Spearman's Rank $\rho$** |

> **Sample Size Precision Rule:** Standard Error of the Mean is $\text{SEM} = \frac{s}{\sqrt{n}}$. To cut SEM (or 95% CI width) in **half**, you must **quadruple ($4\times$)** sample size $n$!

--- 
## 2. Poisson Distribution in Microbiology (Multiplicity of Infection)

When phages infect bacteria randomly at an average Multiplicity of Infection $\text{MOI} = \lambda$, the fraction of cells receiving exactly $k$ phages is:
$$P(k) = \frac{\lambda^k e^{-\lambda}}{k!}$$

* **Uninfected cells ($k = 0$):** $P(0) = e^{-\lambda}$
* **Infected by at least one phage ($k \ge 1$):** $P(k \ge 1) = 1 - e^{-\lambda}$
* **Example ($\text{MOI} = 2.0$, $e^{-2} = 0.1353$):**
  * Uninfected ($k = 0$): **$13.5\%$** (even at $\text{MOI} = 2$, over 1 in 8 cells escape infection!).
  * Singly infected ($k = 1$): $2 \times 0.1353 = \mathbf{27.1\%}$.
  * Multiply infected ($k \ge 2$): $1 - (0.135 + 0.271) = \mathbf{59.4\%}$.

--- 
## 3. Flow Cytometry (FACS): Apoptosis Quadrants vs. Cell-Cycle Histograms

### A. Annexin V–FITC / Propidium Iodide (PI) Apoptosis Assay (LIVE Cells Only!)
| FACS Quadrant | Annexin V (PS) | Propidium Iodide (PI) | Biological State |
| :--- | :---: | :---: | :--- |
| **Lower-Left (LL)** | $-$ | $-$ | **Healthy Viable Cells** (intact membrane, PS inside) |
| **Lower-Right (LR)** | $+$ | $-$ | **Early Apoptotic Cells** (PS flipped out, membrane intact) |
| **Upper-Right (UR)** | $+$ | $+$ | **Late Apoptotic / Secondary Necrotic** (leaky membrane) |
| **Upper-Left (UL)** | $-$ | $+$ | **Primary Necrotic / Bare Nuclei** |

* **Light Scatter:** **FSC (Forward Scatter)** = Cell **Size**; **SSC (Side Scatter)** = Internal **Granularity**.
* **Fatal Lab Trap:** **NEVER fix cells with 70% ethanol** before an Annexin V/PI apoptosis assay—ethanol permeabilizes every membrane and turns 100% of viable cells $\text{PI}^+$!

### B. Cell-Cycle DNA Histograms (Ethanol-Fixed + RNase A + PI)
* **Nocodazole / Colcemid / Taxol:** Sharp **4N ($G_2/M$)** arrest peak.
* **Hydroxyurea / Aphidicolin:** Arrest at **$G_1/S$ boundary (2N)**.
* **Cisplatin (Apoptosis):** Diagnostic **Sub-$G_1$ ($<2N$)** peak from leaked 180-bp DNA ladders.
* **Why RNase A is Mandatory:** PI intercalates both dsDNA and dsRNA; RNase A removes RNA so fluorescence reflects nuclear DNA only. *(Note: PI alone cannot separate $G_2$ from $M$—both are 4N!)*

--- 
### Master All 50 Unit 10 & 13 Part-C Problems
This guide is adapted from **Volume 03 (Units 10 & 13: Ecology & Biophysical Methods)** of the **Cellulum CSIR NET Part-C Mastery Series**—covering Lotka–Volterra, FRET, CD, NMR, ESI-MS, SPR, Microscopy, and Biostatistics.

* **Explore the 9-Volume Series Bundle:** [cellulum.in/#bundles](https://cellulum.in/#bundles)
* **Instant Digital Download on Topmate:** [topmate.io/cellulum/2410801](https://topmate.io/cellulum/2410801)
