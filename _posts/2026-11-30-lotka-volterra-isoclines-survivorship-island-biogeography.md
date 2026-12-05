---
layout: post
title: "Lotka–Volterra Isoclines, Survivorship Curves & Island Biogeography: Visual Guide for CSIR NET"
date: 2026-11-28
categories: [Ecology, CSIR NET Unit 10]
tags: [CSIR NET, Lotka-Volterra, competition isoclines, survivorship curves, MacArthur-Wilson, island biogeography, Unit 10, Part C]
description: "Visual CSIR NET Unit 10 guide to all 4 Lotka-Volterra competition phase-plane isoclines, Type I/II/III survivorship curves on semi-log axes, and MacArthur-Wilson island biogeography."
---

Graph interpretation in **CSIR NET Life Sciences (Unit 10: Ecological Principles)** is one of the fastest ways to bank 4-mark Part-C questions. Three visual models appear repeatedly in NTA exams: **Lotka–Volterra competition phase planes**, **Type I/II/III survivorship curves**, and **MacArthur–Wilson island biogeography plots**. This guide puts all three visual frameworks—and their exact mathematical shortcuts—on one page.

---

## 1. Lotka–Volterra Competition: All 4 Phase-Plane Isocline Outcomes

In the two-species Lotka–Volterra competition model:

$$\frac{dN_1}{dt} = r_1 N_1 \left(\frac{K_1 - N_1 - \alpha N_2}{K_1}\right) \qquad \text{and} \qquad \frac{dN_2}{dt} = r_2 N_2 \left(\frac{K_2 - N_2 - \beta N_1}{K_2}\right)$$

where $\alpha$ ($\alpha_{12}$) is the per-capita competitive effect of Species 2 on Species 1, and $\beta$ ($\beta_{21}$) is the per-capita competitive effect of Species 1 on Species 2. Setting each growth rate to zero gives two straight **Zero Net Growth Isoclines (ZNGIs)**:

* **Species 1 Isocline (Blue):** intercepts the $N_1$-axis at $K_1$ and the $N_2$-axis at $K_1/\alpha$.
* **Species 2 Isocline (Red):** intercepts the $N_1$-axis at $K_2/\beta$ and the $N_2$-axis at $K_2$.

<div style="margin:1.5rem 0;text-align:center;">
<svg viewBox="0 0 760 470" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;background:#ffffff;border:1px solid #cbd5e1;border-radius:10px;font-family:system-ui,-apple-system,sans-serif;">
<rect x="0" y="0" width="760" height="44" rx="10" fill="#0f172a"/>
<text x="380" y="27" text-anchor="middle" fill="#ffffff" font-size="14" font-weight="700">Four Outcomes of Lotka–Volterra Interspecific Competition (Phase-Plane Isoclines)</text>
<line x1="205" y1="58" x2="235" y2="58" stroke="#0284c7" stroke-width="3"/>
<text x="242" y="62" fill="#0f172a" font-size="11.5" font-weight="600">Species 1 Isocline (dN₁/dt = 0)</text>
<line x1="435" y1="58" x2="465" y2="58" stroke="#dc2626" stroke-width="3"/>
<text x="472" y="62" fill="#0f172a" font-size="11.5" font-weight="600">Species 2 Isocline (dN₂/dt = 0)</text>
<rect x="20" y="76" width="350" height="180" rx="8" fill="#f8fafc" stroke="#e2e8f0"/>
<text x="195" y="96" text-anchor="middle" fill="#0f172a" font-size="12" font-weight="700">1. Species 1 Always Wins (Exclusion)</text>
<line x1="65" y1="228" x2="340" y2="228" stroke="#334155" stroke-width="1.5"/>
<line x1="65" y1="228" x2="65" y2="110" stroke="#334155" stroke-width="1.5"/>
<text x="346" y="232" fill="#334155" font-size="11" font-weight="700">N₁</text>
<text x="58" y="108" fill="#334155" font-size="11" font-weight="700">N₂</text>
<line x1="65" y1="125" x2="305" y2="228" stroke="#0284c7" stroke-width="2.5"/>
<line x1="65" y1="168" x2="215" y2="228" stroke="#dc2626" stroke-width="2.5"/>
<circle cx="305" cy="228" r="4.5" fill="#0284c7"/>
<text x="58" y="129" text-anchor="end" fill="#0284c7" font-size="10.5" font-weight="700">K₁/α</text>
<text x="58" y="172" text-anchor="end" fill="#dc2626" font-size="10.5" font-weight="700">K₂</text>
<text x="305" y="244" text-anchor="middle" fill="#0284c7" font-size="10.5" font-weight="700">K₁</text>
<text x="215" y="244" text-anchor="middle" fill="#dc2626" font-size="10.5" font-weight="700">K₂/β</text>
<text x="278" y="136" text-anchor="middle" fill="#0369a1" font-size="10.5" font-weight="700">K₁ &gt; K₂/β</text>
<text x="278" y="151" text-anchor="middle" fill="#0369a1" font-size="10.5" font-weight="700">K₂ &lt; K₁/α</text>
<rect x="390" y="76" width="350" height="180" rx="8" fill="#f8fafc" stroke="#e2e8f0"/>
<text x="565" y="96" text-anchor="middle" fill="#0f172a" font-size="12" font-weight="700">2. Species 2 Always Wins (Exclusion)</text>
<line x1="435" y1="228" x2="710" y2="228" stroke="#334155" stroke-width="1.5"/>
<line x1="435" y1="228" x2="435" y2="110" stroke="#334155" stroke-width="1.5"/>
<text x="716" y="232" fill="#334155" font-size="11" font-weight="700">N₁</text>
<text x="428" y="108" fill="#334155" font-size="11" font-weight="700">N₂</text>
<line x1="435" y1="125" x2="675" y2="228" stroke="#dc2626" stroke-width="2.5"/>
<line x1="435" y1="168" x2="585" y2="228" stroke="#0284c7" stroke-width="2.5"/>
<circle cx="435" cy="125" r="4.5" fill="#dc2626"/>
<text x="428" y="129" text-anchor="end" fill="#dc2626" font-size="10.5" font-weight="700">K₂</text>
<text x="428" y="172" text-anchor="end" fill="#0284c7" font-size="10.5" font-weight="700">K₁/α</text>
<text x="585" y="244" text-anchor="middle" fill="#0284c7" font-size="10.5" font-weight="700">K₁</text>
<text x="675" y="244" text-anchor="middle" fill="#dc2626" font-size="10.5" font-weight="700">K₂/β</text>
<text x="648" y="136" text-anchor="middle" fill="#b91c1c" font-size="10.5" font-weight="700">K₁ &lt; K₂/β</text>
<text x="648" y="151" text-anchor="middle" fill="#b91c1c" font-size="10.5" font-weight="700">K₂ &gt; K₁/α</text>
<rect x="20" y="272" width="350" height="180" rx="8" fill="#f0fdfa" stroke="#99f6e4"/>
<text x="195" y="292" text-anchor="middle" fill="#0f766e" font-size="12" font-weight="700">3. Stable Coexistence (αβ &lt; 1)</text>
<line x1="65" y1="424" x2="340" y2="424" stroke="#334155" stroke-width="1.5"/>
<line x1="65" y1="424" x2="65" y2="306" stroke="#334155" stroke-width="1.5"/>
<text x="346" y="428" fill="#334155" font-size="11" font-weight="700">N₁</text>
<text x="58" y="304" fill="#334155" font-size="11" font-weight="700">N₂</text>
<line x1="65" y1="322" x2="215" y2="424" stroke="#0284c7" stroke-width="2.5"/>
<line x1="65" y1="362" x2="305" y2="424" stroke="#dc2626" stroke-width="2.5"/>
<circle cx="159" cy="386" r="5" fill="#0d9488" stroke="#ffffff" stroke-width="1.5"/>
<text x="172" y="378" fill="#0f766e" font-size="10.5" font-weight="700">(N₁*, N₂*)</text>
<text x="58" y="326" text-anchor="end" fill="#0284c7" font-size="10.5" font-weight="700">K₁/α</text>
<text x="58" y="366" text-anchor="end" fill="#dc2626" font-size="10.5" font-weight="700">K₂</text>
<text x="215" y="440" text-anchor="middle" fill="#0284c7" font-size="10.5" font-weight="700">K₁</text>
<text x="305" y="440" text-anchor="middle" fill="#dc2626" font-size="10.5" font-weight="700">K₂/β</text>
<text x="280" y="330" text-anchor="middle" fill="#0f766e" font-size="10.5" font-weight="700">K₁ &lt; K₂/β</text>
<text x="280" y="345" text-anchor="middle" fill="#0f766e" font-size="10.5" font-weight="700">K₂ &lt; K₁/α</text>
<rect x="390" y="272" width="350" height="180" rx="8" fill="#fffbeb" stroke="#fde68a"/>
<text x="565" y="292" text-anchor="middle" fill="#b45309" font-size="12" font-weight="700">4. Unstable Saddle / Priority Effect (αβ &gt; 1)</text>
<line x1="435" y1="424" x2="710" y2="424" stroke="#334155" stroke-width="1.5"/>
<line x1="435" y1="424" x2="435" y2="306" stroke="#334155" stroke-width="1.5"/>
<text x="716" y="428" fill="#334155" font-size="11" font-weight="700">N₁</text>
<text x="428" y="304" fill="#334155" font-size="11" font-weight="700">N₂</text>
<line x1="435" y1="362" x2="675" y2="424" stroke="#0284c7" stroke-width="2.5"/>
<line x1="435" y1="322" x2="585" y2="424" stroke="#dc2626" stroke-width="2.5"/>
<circle cx="529" cy="386" r="5" fill="#ffffff" stroke="#d97706" stroke-width="2.2"/>
<text x="428" y="326" text-anchor="end" fill="#dc2626" font-size="10.5" font-weight="700">K₂</text>
<text x="428" y="366" text-anchor="end" fill="#0284c7" font-size="10.5" font-weight="700">K₁/α</text>
<text x="585" y="440" text-anchor="middle" fill="#dc2626" font-size="10.5" font-weight="700">K₂/β</text>
<text x="675" y="440" text-anchor="middle" fill="#0284c7" font-size="10.5" font-weight="700">K₁</text>
<text x="648" y="330" text-anchor="middle" fill="#b45309" font-size="10.5" font-weight="700">K₁ &gt; K₂/β</text>
<text x="648" y="345" text-anchor="middle" fill="#b45309" font-size="10.5" font-weight="700">K₂ &gt; K₁/α</text>
<text x="648" y="361" text-anchor="middle" fill="#92400e" font-size="10" font-weight="700">(Founder Wins!)</text>
</svg>
</div>

### 10-Second Phase-Plane Inequality Table

| $N_1$-Axis Comparison | $N_2$-Axis Comparison | Product $\alpha\beta$ | Long-Term Ecological Outcome |
| :---: | :---: | :---: | :--- |
| $K_1 > K_2/\beta$ | $K_2 < K_1/\alpha$ | Any | **Species 1 Always Wins** ($N_1^{\ast} = K_1,\ N_2^{\ast} = 0$) |
| $K_1 < K_2/\beta$ | $K_2 > K_1/\alpha$ | Any | **Species 2 Always Wins** ($N_1^{\ast} = 0,\ N_2^{\ast} = K_2$) |
| $K_1 < K_2/\beta$ | $K_2 < K_1/\alpha$ | $\alpha\beta < 1$ | **Stable Coexistence** (Intraspecific > Interspecific competition) |
| $K_1 > K_2/\beta$ | $K_2 > K_1/\alpha$ | $\alpha\beta > 1$ | **Unstable Equilibrium** (Priority effect — founder wins!) |

### Worked Part-C Mini-Example

Given $K_1 = 600$, $K_2 = 400$, $\alpha = 1.0$, and $\beta = 0.5$:

1. Check both axes: $K_1\ (600) < K_2/\beta\ (400/0.5 = 800)$ **AND** $K_2\ (400) < K_1/\alpha\ (600/1.0 = 600)$ $\implies$ **Stable Coexistence!**
2. Compute equilibrium densities:

$$N_1^{\ast} = \frac{K_1 - \alpha K_2}{1 - \alpha\beta} = \frac{600 - 400}{1 - 0.5} = \mathbf{400} \qquad \text{and} \qquad N_2^{\ast} = \frac{K_2 - \beta K_1}{1 - \alpha\beta} = \frac{400 - 300}{1 - 0.5} = \mathbf{200}$$

> **Examiner Trap:** Crossed isoclines do **NOT** automatically mean stable coexistence! They represent stable coexistence only when $\alpha\beta < 1$ (both inequalities are $<$). When $\alpha\beta > 1$ (both inequalities are $>$), the crossing point is an **unstable saddle**!

---

## 2. Survivorship Curves (Type I, II, III) & the Semi-Log Axis Trap

Survivorship curves plot the number of surviving individuals ($N_x$) from a cohort of $1{,}000$ newborns on a **semi-logarithmic** ($\log_{10} N_x$ vs. Age) scale:

<div style="margin:1.5rem 0;text-align:center;">
<svg viewBox="0 0 700 320" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;background:#ffffff;border:1px solid #cbd5e1;border-radius:10px;font-family:system-ui,-apple-system,sans-serif;">
<rect x="0" y="0" width="700" height="40" rx="10" fill="#0f172a"/>
<text x="350" y="25" text-anchor="middle" fill="#ffffff" font-size="13.5" font-weight="700">Survivorship Curves (Type I, Type II &amp; Type III) on a Semi-Logarithmic Plot</text>
<line x1="95" y1="75" x2="640" y2="75" stroke="#e2e8f0" stroke-dasharray="4 4"/>
<line x1="95" y1="135" x2="640" y2="135" stroke="#e2e8f0" stroke-dasharray="4 4"/>
<line x1="95" y1="195" x2="640" y2="195" stroke="#e2e8f0" stroke-dasharray="4 4"/>
<line x1="95" y1="255" x2="640" y2="255" stroke="#334155" stroke-width="2"/>
<line x1="95" y1="255" x2="95" y2="62" stroke="#334155" stroke-width="2"/>
<text x="84" y="79" text-anchor="end" fill="#334155" font-size="11" font-weight="600">1,000</text>
<text x="84" y="139" text-anchor="end" fill="#334155" font-size="11" font-weight="600">100</text>
<text x="84" y="199" text-anchor="end" fill="#334155" font-size="11" font-weight="600">10</text>
<text x="84" y="259" text-anchor="end" fill="#334155" font-size="11" font-weight="600">1</text>
<text x="26" y="165" text-anchor="middle" fill="#0f172a" font-size="12" font-weight="700" transform="rotate(-90 26 165)">Number of Survivors, Nₓ (Log₁₀ Scale)</text>
<text x="95" y="274" text-anchor="middle" fill="#334155" font-size="11">0%</text>
<text x="231" y="274" text-anchor="middle" fill="#334155" font-size="11">25%</text>
<text x="367" y="274" text-anchor="middle" fill="#334155" font-size="11">50%</text>
<text x="503" y="274" text-anchor="middle" fill="#334155" font-size="11">75%</text>
<text x="640" y="274" text-anchor="middle" fill="#334155" font-size="11">100%</text>
<text x="367" y="298" text-anchor="middle" fill="#0f172a" font-size="12" font-weight="700">Percentage of Maximum Lifespan</text>
<path d="M 95 75 C 330 75, 535 90, 635 255" fill="none" stroke="#0284c7" stroke-width="3.5"/>
<line x1="95" y1="75" x2="635" y2="255" stroke="#0d9488" stroke-width="3.2" stroke-dasharray="7 4"/>
<path d="M 95 75 C 125 225, 250 245, 635 255" fill="none" stroke="#dc2626" stroke-width="3.5"/>
<text x="415" y="88" fill="#0284c7" font-size="12" font-weight="700">Type I (Convex — K-selected)</text>
<text x="415" y="104" fill="#0369a1" font-size="10.5">Humans, Elephants, Large Mammals</text>
<text x="365" y="152" fill="#0f766e" font-size="12" font-weight="700">Type II (Constant qₓ — Birds, Hydra)</text>
<text x="175" y="218" fill="#dc2626" font-size="12" font-weight="700">Type III (Concave — r-selected)</text>
<text x="175" y="234" fill="#b91c1c" font-size="10.5">Oysters, Marine Fish, Annual Weeds</text>
</svg>
</div>

| Curve Type | Semi-Log Shape | Mortality Pattern ($q_x = d_x / N_x$) | Life-History Strategy | Classic Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Type I** | Convex (late drop) | Low juvenile death; sharp old-age senescence | $K$-selected (high parental care) | Humans, elephants, Dall sheep |
| **Type II** | Straight diagonal | Constant mortality rate $q_x$ at all ages | Intermediate | Songbirds, lizards, rodents, *Hydra* |
| **Type III** | Concave (early crash) | Massive early juvenile death; high adult survival | $r$-selected (millions of offspring) | Oysters, marine fish, oak trees |

> **Examiner Trap:** A **Type II** survivorship curve ($N_x = N_0 e^{-mx}$) forms a straight line **ONLY on a semi-logarithmic plot** ($\log_{10} N_x$ vs. Age). On an arithmetic (linear) $N_x$ vs. Age plot, exponential decay curves downward and looks concave!

---

## 3. MacArthur–Wilson Equilibrium Theory of Island Biogeography

On an oceanic island supplied by a mainland pool of $P$ species, **Immigration rate $I(S)$** decreases with species already present (higher on **Near** islands), while **Extinction rate $E(S)$** increases with species present (steeper on **Small** islands).

<div style="margin:1.5rem 0;text-align:center;">
<svg viewBox="0 0 700 330" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;background:#ffffff;border:1px solid #cbd5e1;border-radius:10px;font-family:system-ui,-apple-system,sans-serif;">
<rect x="0" y="0" width="700" height="40" rx="10" fill="#0f172a"/>
<text x="350" y="25" text-anchor="middle" fill="#ffffff" font-size="13.5" font-weight="700">MacArthur–Wilson Island Biogeography: Richness (S*) vs. Turnover Rate (T*)</text>
<line x1="90" y1="265" x2="620" y2="265" stroke="#334155" stroke-width="2"/>
<line x1="90" y1="265" x2="90" y2="62" stroke="#334155" stroke-width="2"/>
<text x="32" y="165" text-anchor="middle" fill="#0f172a" font-size="12" font-weight="700" transform="rotate(-90 32 165)">Rate (Species / Year)</text>
<text x="355" y="305" text-anchor="middle" fill="#0f172a" font-size="12" font-weight="700">Number of Species Present on Island (S)</text>
<text x="90" y="282" text-anchor="middle" fill="#334155" font-size="11" font-weight="600">0</text>
<text x="580" y="282" text-anchor="middle" fill="#334155" font-size="11" font-weight="700">P (Mainland Pool)</text>
<line x1="90" y1="78" x2="580" y2="265" stroke="#0284c7" stroke-width="3"/>
<line x1="90" y1="160" x2="580" y2="265" stroke="#38bdf8" stroke-width="2.5" stroke-dasharray="6 4"/>
<line x1="90" y1="265" x2="520" y2="78" stroke="#dc2626" stroke-width="3"/>
<line x1="90" y1="265" x2="580" y2="155" stroke="#f97316" stroke-width="2.5" stroke-dasharray="6 4"/>
<text x="102" y="75" fill="#0284c7" font-size="11" font-weight="700">Immigration — NEAR Island</text>
<text x="102" y="152" fill="#0284c7" font-size="10.5" font-weight="600">Immigration — FAR Island</text>
<text x="526" y="78" fill="#dc2626" font-size="11" font-weight="700">Extinction — SMALL Island</text>
<text x="586" y="152" text-anchor="end" fill="#ea580c" font-size="10.5" font-weight="600">Extinction — LARGE Island</text>
<circle cx="319" cy="165" r="5.5" fill="#dc2626" stroke="#ffffff" stroke-width="1.5"/>
<text x="319" y="148" text-anchor="middle" fill="#b91c1c" font-size="10.5" font-weight="700">Small + Near = HIGHEST T*</text>
<circle cx="401" cy="197" r="5.5" fill="#0d9488" stroke="#ffffff" stroke-width="1.5"/>
<line x1="401" y1="197" x2="401" y2="265" stroke="#0d9488" stroke-width="1.5" stroke-dasharray="3 3"/>
<text x="401" y="282" text-anchor="middle" fill="#0f766e" font-size="10.5" font-weight="700">S*max</text>
<text x="415" y="194" fill="#0f766e" font-size="10.5" font-weight="700">Large + Near = HIGHEST S*</text>
<circle cx="249" cy="196" r="5" fill="#64748b" stroke="#ffffff" stroke-width="1.5"/>
<line x1="249" y1="196" x2="249" y2="265" stroke="#64748b" stroke-width="1.5" stroke-dasharray="3 3"/>
<text x="249" y="282" text-anchor="middle" fill="#475569" font-size="10.5" font-weight="700">S*min</text>
</svg>
</div>

### Linear MacArthur–Wilson Shortcuts (CSIR NET Numericals)

When immigration $I(S) = I_0(1 - S/P)$ and extinction $E(S) = E_{\max}(S/P)$ are linear:

$$S^{\ast} = P \left(\frac{I_0}{I_0 + E_{\max}}\right) \qquad \text{and} \qquad T^{\ast} = \frac{I_0 \cdot E_{\max}}{I_0 + E_{\max}}$$

* **Worked Mini-Example:** For $P = 100$ species, $I_0 = 20\ \text{species/yr}$, and $E_{\max} = 30\ \text{species/yr}$:

$$S^{\ast} = 100 \left(\frac{20}{20 + 30}\right) = \mathbf{40\ \text{species}} \qquad \text{and} \qquad T^{\ast} = \frac{20 \times 30}{50} = \mathbf{12\ \text{species/yr}}$$

* **4-Corner Island Rule:** **Large + Near** = Highest equilibrium richness ($S^{\ast}_{\max}$); **Small + Near** = Highest species turnover rate ($T^{\ast}_{\max}$); **Small + Far** = Lowest richness ($S^{\ast}_{\min}$); **Large + Far** = Lowest turnover ($T^{\ast}_{\min}$).

> **Examiner Trap:** Equilibrium in MacArthur–Wilson is **dynamic**, never static! At $S^{\ast} = 40$, species turnover $T^{\ast}$ is not zero—12 species go extinct and 12 new species immigrate every year while total richness holds steady at 40.

---

> **Want 50 exam-grade Part-C numericals for Units 10 & 13?**
> Grab **Volume 03: Ecology Models & Biophysical Methods** (covering Logistic MSY $rK/4$, Cohort Life Tables, Leslie Matrices, Shannon/Simpson Diversity, Levins Metapopulations, Beer–Lambert, FRET, CD, NMR, FACS & ANOVA—with 124+ editable equations, a 1-page tear-out formula sheet, and printable revision mind maps) or unlock the complete **9-Volume Bundle (450 Solved Problems)** at [cellulum.in/#bundles](https://cellulum.in/#bundles) or [topmate.io/cellulum](https://topmate.io/cellulum).
