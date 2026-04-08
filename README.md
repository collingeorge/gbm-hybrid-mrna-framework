# A Hypothesis-Generating Translational Framework for Hybrid mRNA Vaccination in Glioblastoma

**Innate Immune Priming, Personalized Neoantigens, and Blood–Brain Barrier Delivery in a Computational and Literature-Based Synthesis**

![Status](https://img.shields.io/badge/Status-Public%20Repository-blue)
![Project](https://img.shields.io/badge/Project-Independent%20Research-blue)
![Framework](https://img.shields.io/badge/Framework-Computational%20%2B%20Literature%20Synthesis-purple)
![Version](https://img.shields.io/badge/Version-9-green)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## Overview

This repository contains an independent computational and literature-based manuscript examining the mechanistic landscape of hybrid mRNA vaccination in glioblastoma (GBM).

The manuscript has two distinct components:

1. **Computational analysis** — an original neoantigen burden characterization applied to TCGA GBM/LGG data (n=243 tumor samples), identifying IDH-wildtype hypermutated tumors as a stratum with substantially higher predicted neoantigen density than IDH-wildtype standard and IDH-mutant comparators. The pipeline is publicly available and reproducible.

2. **Literature synthesis** — a mechanistic review of published preclinical and early clinical evidence for innate immune priming, personalized neoantigen targeting, BBB-penetrating delivery strategies, and checkpoint blockade integration in GBM.

All mechanistic claims are graded by evidentiary strength. No original experiments, preclinical studies, clinical trials, or patient-related activities were conducted. The manuscript is prepared as an independent academic portfolio project and is provided for scholarly communication only.

**The author is a pre-medical student and independent researcher, not a licensed physician or other healthcare professional.**

---

## Manuscript Details

| Field | Detail |
|---|---|
| Title | A Hypothesis-Generating Translational Framework for Hybrid mRNA Vaccination in Glioblastoma |
| Subtitle | Innate Immune Priming, Personalized Neoantigens, and Blood–Brain Barrier Delivery in a Computational and Literature-Based Synthesis |
| Author | Collin B. George, BS |
| ORCID | 0009-0007-8162-6839 |
| Version | 9 (March 2026) |
| Type | Computational analysis + literature synthesis |
| Status | Manuscript draft |

---

## Repository Contents

```text
gbm-hybrid-mrna-framework/
├── CITATION.cff
├── LICENSE
├── README.md
├── main.tex                          # LaTeX source
├── references.bib                    # Verified BibTeX bibliography (12 entries)
├── Figure1.pdf                       # BBB penetration strategies (TikZ)
├── Figure2.pdf                       # Integrated mechanism diagram (TikZ)
├── Figure3.pdf                       # Neoantigen burden by molecular stratum (TCGA)
├── Figure4.pdf                       # TMB–neoantigen correlation by stratum
├── Figure5.pdf                       # Kaplan-Meier OS by molecular stratum
└── Figure6.pdf                       # Within-stratum neoantigen burden vs. OS
```

---

## Computational Analysis

The neoantigen prediction pipeline was applied to the TCGA MC3 unified somatic mutation callset (GDC Data Portal, dbGaP accession phs000178). Samples were stratified into three molecular strata:

- **IDH-wildtype hypermutated** (n=37): median predicted neoantigen burden 9.45 neo/Mb (95% CI 7.55–10.82)
- **IDH-wildtype standard** (n=146): 1.78 neo/Mb (95% CI 1.58–1.92)
- **IDH-mutant grade 4** (n=60): 1.08 neo/Mb (95% CI 0.92–1.22)

Kruskal-Wallis H=118.39, p=1.96×10⁻²⁶; all Dunn pairwise p<0.001. No significant neoantigen–OS association was identified within the hypermutated stratum under standard TMZ-based therapy (Spearman r=−0.09, p=0.579).

**Pipeline tools:** pyensembl (release 108, GRCh38), MHCflurry (Class1PresentationPredictor), six common HLA supertypes as population-level approximation. All code and processed output are in this repository.

All analyses are exploratory and hypothesis-generating. Findings should be interpreted as population-level signal characterization, not patient-level predictive inference.

---

## Scope

The manuscript addresses:

- GBM immunotherapy failure patterns and resistance mechanisms
- Innate immune priming via poly(I:C), RIG-I agonists, and IL-12 mRNA-LNP delivery
- Personalized neoantigen vaccine design and GBM-specific constraints
- BBB-penetrating delivery strategies (peptide-modified LNPs, focused ultrasound)
- Checkpoint blockade integration rationale
- Computational neoantigen burden characterization across TCGA GBM/LGG molecular subtypes
- Translational validation roadmap based on analogous published programs
- Framework limitations and claims boundary

---

## What This Repository Is Not

This is not:

- Medical advice or clinical guidance
- A clinical protocol or treatment recommendation
- A validated therapeutic platform or development-ready construct
- A preclinical development or toxicology package
- An IND submission or regulatory filing
- An official University of Washington or UW Medicine document
- A document reviewed, approved, or authorized for institutional implementation

Any translational application of concepts discussed here would require independent preclinical validation, formal toxicology assessment, regulatory review, appropriate institutional sponsorship, and expert scientific and clinical oversight.

---

## Interpretive Caution

Evidence grades are assigned to all Key Interpretations (Grade A–D) and all Safety and Dosing inferences. No Grade C or D interpretation should be read as an established finding. The integrated construct analyzed in this manuscript has not been tested in human GBM. The computational findings are population-level estimates using population-level HLA supertypes, not individual patient predictions.

---

## Citation

**Vancouver**

```
George CB. A hypothesis-generating translational framework for hybrid mRNA vaccination in glioblastoma: innate immune priming, personalized neoantigens, and blood–brain barrier delivery in a computational and literature-based synthesis [Internet]. Version 9. 2026. Available from: https://github.com/collingeorge/gbm-hybrid-mrna-framework
```

**APA**

```
George, C. B. (2026). A hypothesis-generating translational framework for hybrid mRNA vaccination in glioblastoma: Innate immune priming, personalized neoantigens, and blood–brain barrier delivery in a computational and literature-based synthesis (Version 9) [Manuscript]. GitHub. https://github.com/collingeorge/gbm-hybrid-mrna-framework
```

---

## Data Availability

Computational pipeline code, processed neoantigen prediction output, and analysis figures (Figures 3–6) are available in this repository. Raw TCGA somatic mutation data were obtained from the GDC Data Portal (dbGaP accession phs000178). All cited literature is publicly available.

---

## Author

**Collin B. George, BS**
ORCID: [0009-0007-8162-6839](https://orcid.org/0009-0007-8162-6839)
GitHub: [github.com/collingeorge](https://github.com/collingeorge)

This is an independent scholarly work conducted outside the scope of any employment. It is not affiliated with, endorsed by, reviewed by, or issued on behalf of the University of Washington, UW Medicine, or any pharmaceutical, biotechnology, healthcare, academic, or regulatory organization. All interpretations, conclusions, and any errors are solely the responsibility of the author.

---

## License

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
© 2026 Collin B. George
