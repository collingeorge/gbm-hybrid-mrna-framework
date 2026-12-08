# Integrating Innate Immune Priming, Personalized Neoantigen Targeting, and Blood–Brain Barrier Delivery in Glioblastoma

*A Mechanistic Literature Synthesis and Translational Gap Analysis*

---

## Overview

This repository contains an independent, literature-based mechanistic synthesis examining the evidentiary landscape of hybrid mRNA vaccination in glioblastoma (GBM).

The manuscript reviews published preclinical and early clinical evidence for innate immune priming, personalized neoantigen targeting, BBB-penetrating delivery strategies, and checkpoint blockade integration in GBM. It assembles a dispersed literature into a single mechanistic framework while keeping reported findings distinct from analytical inference, and identifies the specific empirical gaps separating mechanistic plausibility from investigational feasibility.

All mechanistic claims carry an explicit Evidence Support Level (A–D). No original experiments, computational analyses, preclinical studies, clinical trials, or patient-related activities were conducted.

The author is a clinical laboratory scientist and an independent researcher, not a licensed physician.

## Manuscript details

| Field | Detail |
|---|---|
| Title | Integrating Innate Immune Priming, Personalized Neoantigen Targeting, and Blood–Brain Barrier Delivery in Glioblastoma |
| Subtitle | A Mechanistic Literature Synthesis and Translational Gap Analysis |
| Author | Collin B. George, BS |
| ORCID | 0009-0007-8162-6839 |
| Version | 11 (October 2026) |
| Type | Literature synthesis |
| Status | Manuscript draft |

## Repository contents

```
gbm-hybrid-mrna-framework/
├── CITATION.cff
├── LICENSE
├── README.md
├── main.tex          # LaTeX source (canonical)
├── references.bib    # Bibliography (20 entries)
├── Figure1.tex       # BBB penetration strategies (TikZ)
├── Figure2.tex       # Integrated mechanism diagram (TikZ)
├── MANUSCRIPT.md     # Markdown rendition of main.tex
├── main.pdf          # Typeset manuscript, compiled from main.tex
├── Figure1.png       # Figure1.tex, compiled and rasterised
└── Figure2.png       # Figure2.tex, compiled and rasterised
```

`main.tex` is canonical. Its sha256 is
`2ae4c202b90208d9bb94ca46fab7406ba9b00d8e5967b349bddbf222073ef321`.

`MANUSCRIPT.md` is a Markdown rendition of `main.tex`, provided so the
manuscript can be read without a LaTeX toolchain. The text, the evidence labels
and the citations are unchanged from the source; reference numbers follow the
order BibTeX produced for `main.pdf`. Where the two differ in presentation,
`main.tex` governs.

The figures are TikZ `standalone` documents, drawn into `main.tex` with
`\includestandalone` and built from source at compile time. `Figure1.png` and
`Figure2.png` are those same sources compiled and rasterised at 160 dpi, for
`MANUSCRIPT.md` and for readers who cannot compile TikZ. `main.pdf` was built
with `pdflatex` → `bibtex` → `pdflatex` → `pdflatex`; it is a convenience
artifact and can be regenerated from the source files here.

This repository contains the manuscript source and its figures. It does not contain analysis code or datasets, because this version of the manuscript reports no original data. See **Version history** below.

## Scope

The manuscript addresses:

- GBM immunotherapy failure patterns and resistance mechanisms
- Innate immune priming via poly(I:C), RIG-I agonists, and IL-12 mRNA-LNP delivery
- Personalized neoantigen vaccine design and GBM-specific constraints, including the distinction between peptide and nucleic-acid platforms and between MHC class I and class II targets
- BBB-penetrating delivery strategies, and the distinction between peripheral immune priming and intracranial immune modulation
- Checkpoint blockade integration rationale
- The hypermutation paradox: why tumors with the greatest mutational burden are those in which T-cell-directed immunotherapy has performed worst, and what follows for patient selection
- Translational validation dependencies based on analogous published programs
- Framework limitations and an explicit claims boundary

## What this repository is not

This is not:

- Medical advice or clinical guidance
- A clinical protocol or treatment recommendation
- A validated therapeutic platform or development-ready construct
- A preclinical development or toxicology package
- An IND submission or regulatory filing
- A document reviewed, approved, or authorized by any institution

Any translational application of concepts discussed here would require independent preclinical validation, formal toxicology assessment, regulatory review, institutional sponsorship, and expert scientific and clinical oversight.

## Interpretive caution

Evidence Support Levels (A–D) are assigned to all Key Interpretations and to all safety and dosing inferences. **This is a manuscript-specific classification and is not the GRADE certainty-of-evidence methodology.** No Level C or D interpretation should be read as an established finding. The integrated construct discussed in this manuscript has not been tested in human GBM, and the manuscript does not claim novelty relative to existing RNA-based glioma immunotherapy programs.

## Version history

**Version 11 (October 2026)** — The computational neoantigen burden analysis presented in versions 9 and 10, together with its associated figures, tables, and claims, has been **withdrawn from the manuscript**. The analysis was conducted in 2025; its code and processed output are no longer available, and the results could not be independently verified or reproduced. Rather than publish findings that cannot be checked, the computational section has been removed. It is being reconstructed from public data and will be reported separately.

That reconstruction is under way as a separate, pre-specified study:
[hla-approximation-glioma](https://github.com/collingeorge/hla-approximation-glioma).
It asks a narrower question than the withdrawn section did — whether
substituting a fixed panel of common HLA supertypes for patient-specific
genotypes distorts predicted neoantigen burden in low-mutation glioma — and it
commits in advance to reporting the null. Its plan was written before any
prediction was run, which is the specific failure that made the withdrawn
section unverifiable. KI-6 in this manuscript states the proposition that study
is designed to test; nothing in this manuscript depends on its result.

This version also corrects several citation attributions, narrows a number of evidence grades, and adds engagement with the literature on hypermutation and immunotherapy resistance in glioma.

Earlier versions of this manuscript were not publicly released.

## Citation

**Vancouver**

> George CB. Integrating innate immune priming, personalized neoantigen targeting, and blood–brain barrier delivery in glioblastoma: a mechanistic literature synthesis and translational gap analysis [Internet]. Version 11. 2026. Available from: https://github.com/collingeorge/gbm-hybrid-mrna-framework

**APA**

> George, C. B. (2026). *Integrating innate immune priming, personalized neoantigen targeting, and blood–brain barrier delivery in glioblastoma: A mechanistic literature synthesis and translational gap analysis* (Version 11) [Manuscript]. GitHub. https://github.com/collingeorge/gbm-hybrid-mrna-framework

## Data availability

This manuscript is a literature synthesis and reports no original data. All cited sources are publicly available through their respective publishers. The LaTeX source and figure files are in this repository.

## Author

Collin B. George, BS
ORCID: [0009-0007-8162-6839](https://orcid.org/0009-0007-8162-6839)
GitHub: [github.com/collingeorge](https://github.com/collingeorge)

This is independent scholarly work conducted outside the scope of any employment. It is not affiliated with, endorsed by, reviewed by, or issued on behalf of any academic, healthcare, pharmaceutical, biotechnology, or regulatory organization. All interpretations, conclusions, and any errors are solely the responsibility of the author.

## License

Licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0).
© 2026 Collin B. George
