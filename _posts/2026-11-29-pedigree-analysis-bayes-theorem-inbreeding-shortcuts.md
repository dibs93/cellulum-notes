---
layout: post
title: "Human Pedigree Exclusion Rules, Bayes' Theorem & Wright's Inbreeding (F) Shortcuts"
date: 2026-11-29
categories: [Genetics, CSIR NET Unit 8]
tags: [CSIR NET, pedigree analysis, Bayes theorem, Wright inbreeding coefficient, genomic imprinting, Part C]
description: "Learn the 3 instant pedigree exclusion rules, the 2/3 carrier rule, the 1/(2^k+1) Bayesian X-linked shortcut, and Wright's inbreeding coefficient (F) for CSIR NET Unit 8."
--- 
Human pedigree and probability problems in **CSIR NET Life Sciences (Unit 8: Inheritance Biology)** are famous for planting subtle conditional-probability traps. Here are the exact exclusion rules and 10-second mathematical shortcuts to lock in 4 marks every time.

--- 
## 1. The 3 Instant Pedigree Exclusion Rules

Before calculating any probability, eliminate impossible modes of inheritance in 10 seconds:

1. **Two Unaffected Parents $\rightarrow$ Affected Child:** Must be **Recessive**. If the affected child is a **DAUGHTER**, X-linked recessive is **100% ruled out** (her unaffected father cannot pass $X^a$) $\implies$ **Autosomal Recessive (AR)**.
2. **Affected Father $\rightarrow$ Affected Son:** Rules out **ALL X-linked traits** (both XLD and XLR) because fathers pass their Y chromosome to sons $\implies$ **Autosomal Dominant (AD)** or **Y-linked**.
3. **Affected Mother $\rightarrow$ 100% of Children Affected; Affected Father $\rightarrow$ 0% Affected:** **Mitochondrial (mtDNA)** extranuclear inheritance.

--- 
## 2. The Conditional Sibling Trap ($1/9$ vs. $1/36$, NOT $1/81$!)

Suppose two unaffected parents ($Aa \times Aa$) have an affected child ($aa$). What is the probability that their **unaffected** sibling is a carrier ($Aa$)?
* Because $aa$ is ruled out, only 3 genotypes remain ($1\,AA : 2\,Aa$):
$$P(\text{Unaffected Sibling is } Aa) = \frac{2}{3}$$

Now suppose two such unaffected siblings (from unrelated $Aa \times Aa$ families) marry:
* **Probability their 1st child is affected ($aa$):**
  $$P(\text{1st child } aa) = \left(\frac{2}{3}\right)\left(\frac{2}{3}\right)\left(\frac{1}{4}\right) = \frac{1}{9}$$
* **Probability their FIRST TWO children are BOTH affected ($aa$):**
  $$P(\text{Both } aa) = \left(\frac{2}{3}\right)\left(\frac{2}{3}\right)\left(\frac{1}{4}\right)^2 = \frac{4}{9} \times \frac{1}{16} = \mathbf{\frac{1}{36}}$$

> **Examiner Trap:** Never square $1/9 \to 1/81$! The parents do not re-roll their own genotypes before having a second baby. Multiply parental carrier probabilities **once**, then raise **only** the child transmission risk ($1/4$) to the power $k$.

--- 
## 3. Bayesian Posterior Carrier Shortcut for X-Linked Recessives

A healthy woman whose mother is an obligate carrier of Duchenne Muscular Dystrophy ($X^D X^d$) has a prior carrier probability of $1/2$. She marries an unaffected man ($X^D Y$) and has **$k$ consecutive healthy sons**.

Using Bayes' Theorem:
$$P(\text{Carrier} \mid k \text{ healthy sons}) = \frac{\frac{1}{2}\left(\frac{1}{2}\right)^k}{\frac{1}{2}\left(\frac{1}{2}\right)^k + \frac{1}{2}(1)^k} = \mathbf{\frac{1}{2^k + 1}}$$

* **Example ($k = 3$ healthy sons):** Posterior carrier probability $= \frac{1}{2^3 + 1} = \mathbf{\frac{1}{9}}$ ($11.1\%$).
* **Risk that her 4th child (confirmed boy) is affected:** $\frac{1}{9} \times \frac{1}{2} = \mathbf{\frac{1}{18}}$ ($5.56\%$).

--- 
## 4. Wright's Inbreeding Coefficient ($F$) & Consanguinity Ladder

For any closed pedigree loop containing $n$ individuals (excluding the inbred child) passing through non-inbred common ancestors ($F_A = 0$):
$$F = \sum \left(\frac{1}{2}\right)^n \qquad \text{and} \qquad P(aa) = q^2(1 - F) + qF$$

| Consanguineous Union | Shared Ancestors | Individuals in Loop ($n$) | Inbreeding Coefficient ($F$) |
| :--- | :---: | :---: | :---: |
| **Full Siblings** | 2 | 3 | $2 \times (1/2)^3 = \mathbf{1/4}$ ($0.25$) |
| **Uncle–Niece / Half-Siblings** | 2 / 1 | 4 / 3 | $\mathbf{1/8}$ ($0.125$) |
| **First Cousins** | 2 | 5 | $2 \times (1/2)^5 = \mathbf{1/16}$ ($0.0625$) |
| **Half-First Cousins** | 1 | 5 | $1 \times (1/2)^5 = \mathbf{1/32}$ ($0.03125$) |
| **Second Cousins** | 2 | 7 | $2 \times (1/2)^7 = \mathbf{1/64}$ ($0.0156$) |

--- 
## 5. Genomic Imprinting: "Imprinted = Silenced"

In genetics, **imprinted always means methylated and turned OFF**:
* **Maternally Imprinted (Prader–Willi Syndrome, `SNRPN`):** Maternal allele is OFF; only the **paternal** allele is expressed $\implies$ deletion causes disease **ONLY when inherited from the FATHER**.
* **Paternally Imprinted (Angelman Syndrome, `UBE3A`):** Paternal allele is OFF; only the **maternal** allele is expressed $\implies$ deletion causes disease **ONLY when inherited from the MOTHER**.

--- 
### Practice 50 Solved Part-C Problems in MolBio & Genetics
This guide is excerpted from **Volume 02 (Units 3 & 8: Molecular Biology & Inheritance Biology)** of the **Cellulum CSIR NET Part-C Mastery Series**.

* **Explore the 9-Volume Series Bundle:** [cellulum.in/#bundles](https://cellulum.in/#bundles)
* **Instant Digital Download on Topmate:** [topmate.io/cellulum/2410801](https://topmate.io/cellulum/2410801)
