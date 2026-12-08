# Integrating Innate Immune Priming, Personalized Neoantigen Targeting, and Blood–Brain Barrier Delivery in Glioblastoma

*A Mechanistic Literature Synthesis and Translational Gap Analysis*

**Collin B. George, BS** — Independent Researcher, Seattle, Washington, USA
ORCID: [0009-0007-8162-6839](https://orcid.org/0009-0007-8162-6839)

Version 11 · October 2026 · Licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

> **About this rendition.** This is a Markdown rendition of the manuscript, generated
> from the LaTeX source `main.tex` in this repository. `main.tex` is canonical; its
> sha256 is `2ae4c202b90208d9bb94ca46fab7406ba9b00d8e5967b349bddbf222073ef321`. The
> text, the evidence labels and the citations are unchanged from the source. Reference
> numbers follow the order BibTeX produced for the compiled PDF (`main.pdf`), and the
> two figures are the repository's TikZ sources (`Figure1.tex`, `Figure2.tex`) compiled
> and rasterised. This manuscript is a working draft and has not been peer reviewed.

> **Nature of this work.** This manuscript is a literature-based mechanistic synthesis of published preclinical and early clinical studies. No original experimental, clinical, or computational data are reported.
>
> **Author’s standing.** This work was conducted independently, outside the scope of the author’s employment, and does not represent the views of any institution. The author is a clinical laboratory scientist and not a licensed physician.
>
> **Scope.** This manuscript is intended for hypothesis generation. It does not constitute clinical guidance, a validated therapeutic framework, or a development-ready protocol.

## Abstract

Glioblastoma (GBM) remains lethal despite multimodal standard-of-care therapy, with median overall survival under 15 months. Published trial reports and reviews described more than 100 GBM immunotherapy studies as of 2018 that had not established a reproducible overall survival benefit, a pattern that subsequent Phase III trials have continued to recapitulate—attributed to three interconnected barriers: inadequate immune priming in immunologically cold tumors, physical exclusion of therapeutics by the blood–brain barrier (BBB), and a profoundly immunosuppressive local microenvironment [1, 2].

Published studies support a mechanistic rationale for combining innate immune primers—poly(I:C), RIG-I agonist RNA oligonucleotides, and interleukin-12 (IL-12) mRNA—with patient-specific neoantigen mRNA to activate dendritic cells and prime tumor-targeted T-cell responses [3, 4, 5]. Preclinical studies in healthy rodent brain support peptide-modified lipid nanoparticles as a candidate CNS delivery strategy, though the reported gains are in neuronal rather than antigen-presenting-cell transfection, and a human GBM trial supports the procedural feasibility of ultrasound-mediated transient BBB disruption [6, 7]; the magnitude of enhancement achievable for mRNA-LNP-sized payloads in human GBM tumor tissue has not been established. Timed checkpoint blockade has been proposed to exploit vaccine-induced PD-L1 upregulation; optimal timing in GBM has not been empirically determined.

This synthesis organizes a dispersed literature into a single mechanistic framework while preserving the distinction between reported findings and analytical inference, and identifies the specific empirical gaps separating mechanistic plausibility from investigational feasibility. It also examines a tension that any neoantigen-directed strategy in GBM must confront: in glioma, unlike several other solid tumors, the tumors carrying the greatest mutational burden are those in which T-cell-directed immunotherapy has performed worst [8].

**Keywords:** glioblastoma; mRNA vaccine; blood–brain barrier; neoantigens; focused ultrasound; immunotherapy; IL-12; RIG-I ligands; hypermutation; translational oncology

> **KEY INTERPRETATIONS**
>
> **How to read the evidence labels.** Each Key Interpretation carries two labels. The first is an **Evidence Support Level (ESL A–D)** reflecting the strength of the evidentiary base: A = randomized or controlled human clinical data; B = non-randomized human trials or robust preclinical data; C = analytically inferred from mechanistic first principles or cross-tumor extrapolation; D = speculative synthesis without direct supporting evidence. The second identifies the dominant source of uncertainty. *This is a manuscript-specific classification and is not the GRADE certainty-of-evidence methodology.* No ESL C or D interpretation should be read as an established finding.
>
> **KI-1** *ESL C · Analytically Inferred*
>
> The consistent failure pattern across more than 100 single-modality GBM immunotherapy studies reported as of 2018, a pattern continued by subsequent Phase III trials [1, 2], is documented by human clinical evidence. The further proposition—that simultaneous operation of three resistance mechanisms explains this pattern, and that integrated multi-component approaches are therefore more likely than sequential monotherapy to address them—is an inference from that pattern rather than a demonstrated result. No evidence establishes that any specific integrated construct achieves this outcome in human GBM.
>
> **KI-2** *ESL B for components, C for the combination · Preclinical Only*
>
> Poly(I:C) as a vaccine adjuvant, and IL-12-encoding mRNA delivered by lipid nanoparticles, each have independent preclinical support for dendritic cell activation and type I interferon induction [5, 4, 9]. The cited studies do not test the three-component co-formulation described in this synthesis, and their combination is therefore an analytical construct. No evidence establishes safety or efficacy at any dose for human intracranial delivery.
>
> **KI-3** *ESL B for procedural feasibility only · Protocol-Conditioned*
>
> Ultrasound-mediated transient BBB disruption has demonstrated procedural tolerability in a first-in-man single-arm trial in recurrent GBM (NCT02253212), in which 19 of 21 implanted patients received at least one sonication across 65 monthly sessions, with BBB disruption visible on T1-weighted MRI in 52 sonications and treatment-related adverse events reported as transient and manageable [7]. This supports procedural feasibility in selected patients under monitoring, using an implanted single-element device. It does not establish generalized safety, does not transfer to transcranial MRI-guided phased-array systems, and does not establish therapeutically meaningful enhancement of mRNA-LNP delivery (≈100 nm payload) to GBM parenchyma—the principal empirical gap for the delivery arm of this synthesis.
>
> **KI-4** *ESL B for peptide platforms · Limited, Non-Randomized Human Data*
>
> Personalized neoantigen vaccination reliably generates measurable tumor-specific T-cell responses in GBM across small, uncontrolled early-phase studies, and vaccine-primed T cells have been traced from peripheral blood into intracranial tumor [10, 11, 12, 13]. *The cited studies used peptide or DNA platforms, not mRNA-lipid nanoparticle platforms.* Platforms differ in antigen processing, delivery, innate activation, and manufacturing, and immunogenicity demonstrated for one does not establish it for another. Immunogenicity in these studies is consistent; clinical efficacy is not established, and no randomized comparison demonstrating survival benefit exists for any vaccine platform in GBM.
>
> **KI-5** *ESL D · Analytically Inferred*
>
> The integration of innate immune priming, personalized neoantigen mRNA, BBB-penetrating delivery, and timed checkpoint blockade is consistent with published mechanistic literature as a conceptual framework. Whether component interactions are additive, synergistic, or antagonistic requires experimental validation and cannot be determined by literature synthesis.
>
> **KI-6** *ESL C · Analytically Inferred*
>
> Predicted neoantigen burden alone is unlikely to identify glioma strata susceptible to antigen-directed immunotherapy. Clonality, timing of mutation acquisition, antigen-presentation competence, and mutational provenance are each mechanistically implicated and may be more informative than burden. Hypermutated GBM may exhibit increased candidate antigen *quantity* without corresponding increases in antigen *quality*, clonality, or therapeutic susceptibility [8]. This proposition is testable computationally and is not established here.

## Introduction

### The Clinical Problem in Glioblastoma

Glioblastoma (GBM) is the most common and lethal primary brain malignancy in adults. Despite maximal surgical resection, concurrent temozolomide chemotherapy, and radiotherapy, median overall survival remains approximately 15 months [1]. Rapid proliferation, diffuse infiltration, and heterogeneity contribute to this outcome, but the literature also identifies a distinct immunologic failure pattern: GBM appears to actively suppress immune responses in ways that differ fundamentally from immunotherapy-responsive malignancies.

Across more than 100 reported GBM immunotherapy studies, no reproducible overall survival benefit has been established, including in multiple Phase III checkpoint inhibitor trials [1, 2]. CheckMate-143 found no survival benefit from nivolumab versus bevacizumab in recurrent disease [2]; subsequent Phase III evaluation in newly diagnosed disease has not altered that picture. Published analyses attribute this failure to GBM’s immunologically cold characteristics: low tumor mutational burden (typically \<10 mutations/Mb), sparse T-cell infiltration, and a microenvironment dominated by myeloid-derived suppressor cells, regulatory T cells, and M2-polarized macrophages [1].

That characterization requires qualification, because the vaccine literature since 2019 is not uniformly negative. Keskin et al. showed in a phase I/Ib study that personalized multi-epitope neoantigen vaccination in newly diagnosed GBM generated circulating polyfunctional neoantigen-specific CD4+ and CD8+ responses, and that single-cell T-cell receptor analysis could trace neoantigen-specific T cells from peripheral blood into the intracranial tumor [10]. A phase IIa open-label study of the survivin peptide vaccine SurVaxM with adjuvant temozolomide in 63 evaluable patients met its primary endpoint, with 95.2% progression-free at six months from diagnosis, and median progression-free survival of 11.4 months and median overall survival of 25.9 months measured from first vaccine dose [14]. A phase 1 trial of a personalized multivalent neoantigen DNA vaccine in MGMT-unmethylated disease vaccinated nine patients with up to 40 neoantigens each, without dose-limiting toxicity, and reported median overall survival of 16.3 months with 33% alive at two years [13].

These results should be read for what they are. None is a randomized demonstration of survival benefit: the SurVaxM study was single-arm with overall survival indexed to first vaccine dose rather than to diagnosis, and the neoantigen studies are small early-phase trials whose primary endpoints were safety, feasibility, and immunogenicity. They establish that this class of intervention is tolerable and reliably immunogenic in GBM, which the checkpoint-inhibitor literature did not. They do not establish efficacy, and the randomized evidence that would is not yet available. The accurate statement is therefore narrower than “nothing has worked”: single-modality checkpoint blockade has failed reproducibly, while vaccine approaches have shown consistent immunogenicity without yet demonstrating survival benefit in controlled comparison.

### Three Interconnected Barriers

Published reviews identify three principal barriers to immunotherapy efficacy in GBM [1].

First, inadequate immune priming: GBM generates relatively few neoantigens and lacks danger signals that normally activate dendritic cells. Without appropriate antigen presentation, the adaptive immune system does not mount a meaningful anti-tumor response.

Second, the BBB physically restricts access of systemic therapeutics, including immune effectors and large-molecule vaccines. Heterogeneous focal disruption from tumor neovascularization is insufficient for consistent delivery [1].

Third, local immunosuppression: even when T cells infiltrate the tumor microenvironment, hypoxia, necrosis, and immunosuppressive cytokine gradients favor T-cell exhaustion over tumor killing.

These three are a conceptual simplification rather than an exhaustive account. Antigen-presentation machinery defects, HLA loss or downregulation, intratumoral heterogeneity, treatment-associated lymphopenia, corticosteroid exposure, and antigen escape each bear on whether any vaccine strategy succeeds. Intratumoral heterogeneity and clonality are taken up in Section 5.1 and corticosteroid exposure in Section 4.2; the remainder are noted here as constraints this synthesis does not resolve.

### Rationale for a Hybrid mRNA Vaccine Approach

Published GBM immunotherapy programs have generally addressed individual barriers in isolation rather than in combination. mRNA platforms, validated clinically during the COVID-19 programs, enable rapid production with adjuvant properties through lipid nanoparticle (LNP) delivery [3]. Personalized neoantigen vaccines have demonstrated immunogenicity in early-phase trials, in GBM using peptide platforms [11] and in pancreatic cancer using individualized RNA [15].

This synthesis examines whether published preclinical and early clinical findings support a coherent mechanistic rationale for integrating innate immune priming, BBB-penetrating delivery, personalized neoantigen targeting, and timed checkpoint blockade as a coordinated response to all three barriers simultaneously. It does not validate, test, or develop any therapeutic construct.

### Scope and Author’s Standpoint

> **What this synthesis does.** It reviews published evidence for conceptual synergies across mRNA vaccines, ultrasound-mediated BBB disruption, and checkpoint inhibition in GBM. It proposes a translational reasoning framework derived from the cited literature. It identifies knowledge gaps for expert consideration.
>
> **What this synthesis does not do.** It does not present original experimental, clinical, or computational data. It does not constitute a validated therapeutic platform, clinical protocol, or regulatory documentation.
>
> **Interpretive scope.** Translational application would require independent expert evaluation, institutional sponsorship, and regulatory review.

### Literature Search Methodology

Candidate literature was identified by structured PubMed queries across eight mechanistic domains—GBM immunotherapy, neoantigen mRNA vaccines, lipid nanoparticle CNS delivery, ultrasound-mediated BBB disruption, IL-12 mRNA-LNP delivery, RIG-I agonists in cancer, checkpoint blockade in GBM, and glioma hypermutation—covering publications from January 2015 through October 2026. The exact queries, execution date, and record counts are given in Appendix A. Citation chaining from key reviews and general literature searching were also used informally to locate sources; those paths were not logged and are not reproducible.

Sources were selected purposively rather than by formal screening: no title-and-abstract screen was conducted against pre-specified criteria, and no records were formally excluded. Every source cited is a peer-reviewed journal publication; no preprints, conference abstracts, or non-indexed sources are cited. Appendix A states what follows from this selection process and what it means for the weight a reader should place on the citation base.

This is a focused narrative synthesis and was not conducted under PRISMA methodology. It is a selective mechanistic argument rather than an exhaustive evidence review, and should be read as such.

## Potential Mechanisms: A Literature-Based Account

Published preclinical and clinical reports support a mechanistic rationale for a hybrid vaccine approach to GBM across four components: innate immune priming, personalized neoantigen targeting, BBB-penetrating delivery, and checkpoint blockade. The following sections describe mechanisms reported in individual studies. None of the integrated combinations described here have been tested in human subjects in this specific form, and where this text draws a component together into a combined construct, that combination is the author’s analytical construction rather than a reported experiment.

**Delivery route.** For analytic purposes, this synthesis frames the construct around systemic intravenous administration of mRNA-LNPs, with BBB-penetrating modifications as candidate delivery enhancers. Intratumoral direct injection bypasses the BBB constraint but introduces different access limitations. Dosing and tolerability data from intratumoral and systemic routes are not interchangeable.

**A distinction that the delivery argument depends on.** Personalized cancer vaccines are generally designed to induce antigen presentation in peripheral lymphoid tissue, not within the tumor. Antigen does not necessarily need to cross the BBB for systemic anti-tumor T-cell responses to develop; activated lymphocytes must subsequently traffic into the tumor and retain effector function. This synthesis therefore distinguishes two architectures with different delivery requirements: *peripheral priming*, in which antigen-encoding mRNA reaches peripheral antigen-presenting cells, and *intracranial immune modulation*, in which innate agonists or cytokine-encoding RNA alter the local immunosuppressive environment. A BBB-penetrating formulation is relevant to the second and may be unnecessary for the first. Conflating them obscures which component must reach which compartment.

This is not merely a conceptual preference. Keskin et al. vaccinated peripherally and then, using single-cell T-cell receptor sequencing, traced neoantigen-specific T cell clones from peripheral blood into resected intracranial tumor tissue [10]. Peripheral priming followed by trafficking is therefore an empirically observed route in human GBM, not a theoretical one, and it requires no engineered BBB crossing of the vaccine itself.

### Innate Immune Priming

Ammi et al. [5] reviewed poly(I:C) as a cancer vaccine adjuvant, describing pattern recognition receptor signaling in antigen-presenting cells—particularly dendritic cells—with downstream dendritic cell maturation, upregulation of co-stimulatory molecules (CD80/86), and chemokine release (CXCL10, CCL5) recruiting natural killer cells and macrophages. Poly(I:C) principally engages TLR3 and MDA5 depending on formulation and localization, and is not functionally interchangeable with a purpose-designed RIG-I ligand.

Separately, Liu et al. [4] reported that intratumoral delivery of IL-12 and IL-27 mRNA by lipid nanoparticles enhanced antitumor immune responses and inhibited tumor growth in murine models at the doses examined. Sayour et al. [9] reported that RNA-loaded lipid nanoparticles primed systemic and intratumoral immune milieus in preclinical models. IL-12 is an immunomodulatory cytokine acting on NK cells and T-cell differentiation; it is not a pathogen-associated molecular pattern and does not activate dendritic cell pattern recognition receptors directly.

**What the cited studies do not show.** No cited study tests the co-formulation of poly(I:C), RIG-I agonist oligonucleotides, and IL-12 mRNA within a single LNP. That combination is assembled here from separate research programs and should be read as an analytical construct. mRNA expression is transient in reported preclinical systems, typically 24–72 hours; this describes the expression window and does not establish that downstream cytokine activity, tissue inflammation, or adverse effects are confined to the same interval. Findings derive from murine models whose cell lines may not recapitulate GBM’s immunological cold state, and animal tolerability data do not establish a safe or effective dose range for human intracranial delivery.

### Personalized Neoantigen Targeting

Clinical neoantigen vaccine programs generally use tumor exome and transcriptome sequencing to identify patient-specific mutations, followed by bioinformatic prioritization of candidate MHC-presented epitopes [11, 12]. When LNPs deliver neoantigen mRNA to dendritic cells, reported studies describe endogenous synthesis, proteasomal processing, and MHC-I loading, priming CD8+ T cells through an endogenous presentation pathway that resembles viral antigen processing [3].

**Platform distinction.** The GBM clinical series cited above used peptide-based vaccines. GAPVAC-101 evaluated actively personalized vaccination with selected peptides including both shared tumor-associated antigens and patient-specific neoepitopes [12]; Latzer et al. reported a real-world observational series of personalized peptide vaccination [11]. These support immunogenicity of personalized antigen targeting in GBM. They do not establish immunogenicity of mRNA-LNP delivery of the same antigens.

**Class II antigens are not peripheral to this problem.** A substantial portion of the glioma vaccine literature concerns CD4+ responses and MHC class II presentation. The IDH1 R132H neoepitope, the basis of the NOA-16 vaccination trial, is presented on MHC class II and drives mutation-specific Th1 responses [16]. Any antigen-selection strategy restricted to MHC class I predictions will systematically exclude this category of target.

**GBM-specific constraint.** GBM’s low tumor mutational burden (typically \<10 mutations/Mb) is a substantial challenge documented throughout the literature. After bioinformatic filtering for MHC binding affinity, expression level, clonality, and self-antigen homology, neoantigen yield may be insufficient for a purely personalized approach in some patients, potentially requiring supplementation with shared tumor-associated antigens such as EGFRvIII or IL-13Rα2 [3, 11].

### Co-formulation: Rationale and Unresolved Incompatibilities

Co-encapsulation of innate primers and neoantigen mRNA within the same LNP has been proposed as a strategy to coordinate innate activation and antigen presentation in the same cellular compartment [3]. The mechanistic logic rests on an assumption requiring explicit acknowledgment: that both payloads reach the same dendritic cell and are released with sufficiently overlapping kinetics to produce coordinated signaling. Differential payload distribution across LNP populations, heterogeneous endosomal escape efficiency, and discordant translation kinetics between innate-activating RNA oligonucleotides and protein-encoding neoantigen mRNA could decouple these signals temporally or spatially.

A second incompatibility deserves more weight than it usually receives. Innate immune stimulation and efficient therapeutic mRNA translation are not automatically compatible: activation of antiviral RNA-sensing pathways can suppress translation, accelerate RNA degradation, and alter cell viability. For a platform depending on sustained antigen or IL-12 production, excessive innate activation could *reduce* expression of the intended therapeutic mRNA. The concern is most acute for direct RIG-I agonism, and bears on RNA chemistry, nucleoside modification, and formulation choices simultaneously.

This remains an ESL C inference. Whether synergy exists at all for this combination has not been empirically established; component interactions could prove additive, synergistic, or antagonistic.

### Blood–Brain Barrier Penetration Strategies

Two approaches to moving a therapeutic payload across the BBB have received sustained attention, and are compared schematically in Figure 1. Both address payload transport. Neither addresses lymphocyte trafficking, which is a distinct problem considered separately below.

**Peptide-modified LNPs.** Conjugation of targeting peptides to LNP surfaces has been investigated for receptor-mediated transcytosis across brain endothelium. Han et al. [6] functionalized LNPs by click chemistry with peptides targeting receptors overexpressed on brain endothelial cells and neurons—RVG29, T7, AP2, and mApoE—and reported that peptide functionalization enhanced mRNA transfection in the mouse brain while reducing hepatic delivery after systemic administration, with RVG29 LNPs specifically improving *neuronal* transfection *in vivo*.

Three caveats follow directly from what that study measured, and they are more limiting for the present application than the general caveats about species differences and receptor variability.

First, the reported *in vivo* endpoint is transfection of neurons in healthy mouse brain. It is not delivery to a tumor, not delivery to professional antigen-presenting cells, and not measured in a glioma model. Second, neuronal tropism is an asset for neurological indications and a limitation here: a formulation that preferentially transfects neurons would increase brain delivery without improving vaccine-mediated antigen presentation, because the destination cell type determines whether antigen is presented at all. Third, the peptides evaluated target endothelial and neuronal receptors; none is selected for uptake by dendritic cells, macrophages, or glioma cells.

This is the clearest illustration in the present synthesis of why barrier crossing and therapeutic delivery are not the same problem. The peptide-LNP literature is genuinely encouraging for CNS mRNA delivery in general, and does not yet speak to the delivery requirements of a GBM vaccine in particular. Clinical validation in human subjects is limited, and delivery efficiency for ≈100 nm mRNA-LNP payloads into tumor tissue remains unestablished.

**Ultrasound-mediated BBB disruption.** Ultrasound with systemic microbubbles transiently opens the BBB through acoustic cavitation, creating reversible sonoporation without permanent tissue damage. Idbaih et al. [7] reported a first-in-man, single-arm trial (NCT02253212) in recurrent GBM using an implanted 1 MHz, 11.5 mm cranial ultrasound device (SonoCloud-1) activated monthly before intravenous carboplatin. Of 21 patients implanted, 19 received at least one sonication; across 65 sessions, BBB disruption was visible on T1-weighted MRI in 52. Treatment-related adverse events were reported as transient and manageable, including transient edema at one hour and day 15, with no carboplatin-related neurotoxicity observed.

Three distinctions matter for the present synthesis. First, this is an *implanted single-element* device, not transcranial MRI-guided focused ultrasound; the two differ in targeting, coverage, acoustic parameters, and risk profile, and results do not transfer between them. Second, the treated volume is constrained by an 11.5 mm emitter, which bears directly on what fraction of an infiltrative tumor could realistically be exposed. Third, demonstrated opening to a gadolinium-sized contrast agent does not establish transport of a ≈100 nm lipid nanoparticle; the magnitude achievable for mRNA-LNP payloads in human GBM remains to be established.

The trial also reported longer median overall survival among patients with clear BBB disruption than among those with poor or absent disruption. That comparison stratifies patients post hoc on a response variable in a single-arm study, and patients whose BBB opened effectively may differ systematically in skull characteristics, tumor location, or functional status. It is not evidence that BBB disruption improves survival and is not treated as such here.

![Figure 1](Figure1.png)

**Figure 1.** BBB penetration strategies for potential mRNA-LNP delivery to GBM. (A) Peptide-modified LNPs bearing RVG29, T7, AP2, or mApoE undergo receptor-mediated transcytosis; reported *in vivo* gains are in neuronal transfection in healthy rodent brain, not in tumor or antigen-presenting-cell delivery, and human translational data are limited [6]. (B) Ultrasound with systemic microbubbles creates transient, reversible BBB opening. Panel B depicts a transcranial transducer schematically; the cited human experience used an implanted single-element device, and enhancement magnitude for mRNA-LNP payloads in human GBM has not been established [7]. Both panels are schematic and not drawn to scale.

### Checkpoint Blockade Integration

Preclinical studies and clinical reasoning support a potential interaction between vaccine-induced immune activation and anti-PD-1 therapy. Vaccine-induced T-cell activation upregulates PD-L1 on tumor cells and antigen-presenting cells; checkpoint inhibitors are designed to counteract this [1]. Timing intervals extrapolated from other tumor types would require GBM-specific empirical validation.

Taken together, the cited literature supports an integrated mechanistic model—innate priming activating antigen-presenting cells, neoantigen presentation driving clonal T-cell expansion, chemokine-directed trafficking of effector T cells into the CNS, and checkpoint blockade sustaining effector function within the tumor microenvironment—as a framework for experimental investigation (Figure 2). Enhanced payload delivery across the BBB is a separate requirement, relevant to intracranial immune modulation rather than to lymphocyte entry. Whether any of this translates to meaningful clinical benefit in GBM is not established.

![Figure 2](Figure2.png)

**Figure 2.** Conceptual integrated mechanism of the hybrid mRNA vaccine approach, synthesized from published literature. The figure distinguishes two compartments and two distinct crossing problems. In the periphery, mRNA-LNPs deliver innate primers and neoantigen mRNA to dendritic cells, driving antigen presentation, CD8+ priming, and clonal expansion. Effector T cells then enter the CNS by chemokine-directed adhesion and diapedesis—a trafficking problem, not a payload-delivery problem, and one that ultrasound-mediated opening and peptide-modified LNPs do not address. Those delivery strategies instead support a separate, optional arm (dashed) in which innate agonists or cytokine-encoding RNA are delivered intracranially to modify the local immunosuppressive environment. Dendritic-cell-derived cytokines condition that environment; tumor cell killing is attributed to effector T cells. Checkpoint blockade acts on T cells within the tumor microenvironment rather than on tumor cells directly. Each arrow represents a mechanistic step requiring experimental validation; the integrated sequence has not been tested in human subjects in this combined form, and all specific parameters would require empirical determination.

### Relationship to Existing RNA-Based GBM Programs

The framework described here overlaps substantially with an active line of RNA-based glioma immunotherapy. Mendez-Gomez et al. [17] reported that multilamellar RNA lipid particle aggregates stimulate innate immune responses including RIG-I-associated signaling, with activity in preclinical glioma models, canine glioma, and preliminary observations in a small number of human GBM patients. That program couples RNA-mediated innate activation with tumor-derived antigen in a single platform.

Stating this plainly: the present synthesis does not describe a novel construct relative to that work. Its contribution is organizational and critical—separating reported findings from analytical inference, distinguishing peripheral priming from intracranial modulation, and identifying the specific empirical gaps that any program of this type must close. Readers evaluating novelty should weight the Mendez-Gomez program accordingly.

## Safety and Dosing: Published Evidence

This section reviews the character and limits of safety information reported in published clinical and preclinical studies. It does not constitute dosing recommendations, clinical guidance, or a toxicology assessment. It deliberately reports no numeric dose figures; Sections 3.1 and 3.3 explain why. Safety of individual components does not establish safety of any combination, and tolerability does not transfer across formulations, routes, species, or indications.

### Poly(I:C) and RIG-I Ligands

Synthetic double-stranded RNA has been investigated as a vaccine adjuvant across multiple formulations and routes, with systemic administration associated with flu-like symptoms, transient transaminase elevation, and hypotension at higher dose levels [5]. Locally delivered preparations in preclinical models produce adjuvant effects at substantially lower absolute quantities than systemic regimens.

Poly(I:C), poly-ICLC, and related preparations are not interchangeable. They differ in stabilization chemistry, nuclease resistance, half-life, receptor engagement, and toxicity profile, and dose figures do not transfer between them, nor between routes, nor between species.

For that reason this section reports no numeric dose ranges. Any figure specific enough to be useful would be specific to a formulation, route, and indication that this synthesis does not propose, and quoting ranges across incommensurable preparations would create a false impression of a dosing rationale where none exists. These data support only an ESL C inference that local delivery may produce adjuvant effects at lower absolute doses than systemic administration. No safe or effective dose range for intracranial delivery in humans is established.

### IL-12 mRNA

Systemic recombinant IL-12 protein demonstrated a narrow therapeutic window in early clinical experience, with hepatotoxicity and hematologic suppression at higher dose levels. Liu et al. [4] reported acceptable tolerability of intratumoral IL-12 mRNA-LNP administration in murine models. Potential advantages of mRNA delivery over protein administration include transient local expression, lower peak systemic concentrations, and LNP-mediated tissue targeting—each of which is conditional on achieving the intended biodistribution, and none of which follows from the use of mRNA as such.

These data support an ESL C inference that mRNA delivery may produce a more favorable local tolerability profile than systemic protein at equivalent immunologic doses. No safe dose range for intracranial IL-12 mRNA delivery in humans is established, and the inference does not transfer to the systemic intravenous route framed in Section 2.

### Neoantigen mRNA

Two clinical RNA vaccine programs are frequently cited together in this context and should be distinguished, because they differ in antigen strategy, formulation, and what their tolerability data can support.

**BNT111 (melanoma FixVac)** is *not* a neoantigen vaccine. It targets four non-mutated, shared tumor-associated antigens prevalent in melanoma, and was evaluated intravenously in a first-in-human dose-escalation trial (Lipo-MERIT, NCT02410733), alone or with PD-1 blockade, producing durable objective responses and strong CD4+ and CD8+ responses against the vaccine antigens in checkpoint-inhibitor-experienced patients [18]. Its relevance here is to shared-antigen supplementation, not to personalized neoantigen targeting.

**BNT122 (autogene cevumeran)** is individualized, encoding up to 20 neoantigens per patient synthesized from resected tumor. In adjuvant pancreatic cancer it was administered with atezolizumab and mFOLFIRINOX; it was tolerable and induced de novo neoantigen-specific T cells in 8 of 16 patients [15]. Because it was given within a multi-agent regimen, its tolerability is not attributable to the vaccine in isolation.

Both use RNA-lipoplex (RNA-LPX) formulations rather than the ionizable-lipid LNPs discussed elsewhere in this synthesis. The distinction is not cosmetic: RNA-LPX is engineered for intravenous delivery to antigen-presenting cells in lymphoid tissue, particularly spleen, and its biodistribution, manufacturing, and innate-activation profile differ from LNPs designed for parenchymal or hepatic delivery. That these programs succeed by targeting peripheral lymphoid APCs rather than tumor tissue is itself evidence for the peripheral-priming architecture distinguished in Section 2.

This section reports no numeric dose figures for the same reason given in Section 3.1. The principal theoretical risk common to both is autoimmune cross-reactivity from epitopes sharing homology with self-antigens. Tolerability established for one RNA product, in one formulation, in one indication, within one combination regimen, does not transfer to a multi-component construct containing innate agonists and cytokine-encoding mRNA delivered to the CNS. No safe or immunogenic dose for GBM is established, and this synthesis makes no claim to the contrary at any evidence level.

### Manufacturing Timelines

Published programs describe personalized mRNA vaccine manufacturing workflows, but timelines and scalability vary substantially across institutional settings [3, 11]. Steps include whole-exome and transcriptome sequencing, bioinformatic neoantigen prioritization, mRNA synthesis and purification, LNP formulation, and quality control release testing. For a disease with a median survival measured in months, manufacturing turnaround is a clinical constraint and not solely a logistical one.

### Ultrasound-Mediated BBB Disruption: Safety

The published first-in-man trial of ultrasound-mediated BBB disruption in recurrent GBM reported treatment-related adverse events as transient and manageable across 65 monthly sonication sessions in 19 patients, including transient edema at one hour and day 15, with no chemotherapy-related neurotoxicity observed [7]. GBM-specific risks include disruption of already-compromised tumor vasculature and edema in patients with limited intracranial reserve. The fraction of relevant tumor volume that can be safely exposed to repeated opening is not established, and is additionally constrained by emitter geometry in implanted single-element systems.

These data support an ESL B inference limited to procedural feasibility in selected patients under monitoring, with the specific device studied. Optimal acoustic parameters for large-payload mRNA-LNP delivery have not been established.

## Validation Roadmap: Analogous Published Programs

This section summarizes how analogous translational oncology programs have been structured in the published literature. It is included to contextualize the distance between mechanistic rationale and clinical translation. It does not constitute a proposed protocol, development plan, or regulatory pathway from this author.

### Computational and Preclinical Validation

Published translational programs typically begin with computational optimization, followed by cell-based and animal-model validation. For a construct of this type, relevant modeling domains would include LNP biodistribution, cytokine exposure profiles, dosing interval logic, and ultrasound parameter selection. Published physiologically based pharmacokinetic frameworks for LNPs may be adaptable to brain-specific compartments and ultrasound-mediated permeability changes, although such adaptation would itself require validation.

Antigen-selection pipelines occupy the earliest analytical stage. Their outputs are predicted candidate epitopes, not confirmed neoantigens: prediction establishes neither expression, nor processing, nor presentation, nor T-cell recognition. Published pipelines increasingly incorporate patient-specific HLA genotypes, matched RNA expression filtering, clonality estimation, and MHC class II prediction, each of which materially changes the candidate set.

Cell-based validation in analogous programs has focused on dendritic-cell activation, cytokine release, and T-cell priming capacity, often using primary human PBMC-derived systems [3]. Such assays can establish whether candidate constructs induce the intended innate and adaptive signals, but do not resolve delivery, biodistribution, or CNS-specific tolerability.

Animal-model validation introduces additional trade-offs. Orthotopic patient-derived xenograft models may better reflect GBM architecture, whereas syngeneic immunocompetent models better preserve host immunity but sacrifice patient-specific neoantigen heterogeneity. Humanized systems may permit assessment of vaccine-induced T-cell responses, but graft-versus-host effects and incomplete immune reconstitution complicate interpretation [17]. No single model resolves all of these constraints.

### Early-Phase Clinical Translation and Biomarkers

Published early-phase GBM neoantigen vaccine trials commonly report enrollment criteria such as newly diagnosed status, planned gross total resection, adequate tissue for sequencing, and preserved functional status [3, 11]. These reported design features illustrate the practical dependencies of personalized vaccine programs: tissue quality, sequencing yield, manufacturing turnaround, and sufficient clinical stability to allow individualized production.

Published biomarker programs in analogous trials have evaluated neoantigen quality, baseline immune infiltrate composition, DNA repair signatures, HLA context, and other candidate predictive or pharmacodynamic measures [3, 11]. For any future GBM program of this general type, biomarker development would not be ancillary; it would be central to determining whether the platform is biologically active, whether delivery occurred, and whether any immune response reached the tumor microenvironment.

Corticosteroid exposure deserves explicit attention in this setting, and the evidence for it is unusually direct. Dexamethasone is widely used for peritumoral edema in GBM and is lymphodepleting. In the phase I/Ib neoantigen vaccine study, the patients who generated circulating neoantigen-specific T-cell responses were those who did not receive dexamethasone [10]; in a later personalized DNA vaccine trial, the single evaluated patient who failed to show T-cell activation and expansion was the one receiving dexamethasone [13]. Two independent trials, two platforms, the same confound. Any vaccine program in this disease must account for steroid exposure in both design and analysis, and a trial that does not record it cannot interpret its own immunogenicity data.

### Manufacturing and Regulatory Dependencies

Published regulatory and manufacturing literature on personalized cancer vaccines identifies several non-negotiable dependencies: validated chemistry, manufacturing, and controls for LNP-mRNA production; preclinical safety packages; GMP manufacturing capacity; IRB approval with robust informed consent; and multidisciplinary expertise spanning neuro-oncology, neurosurgery, immunology, radiology, and regulatory affairs. These dependencies are not peripheral implementation details. They are the practical threshold between mechanistic plausibility and investigational feasibility.

## Discussion

Taken together, the cited literature supports a mechanistically coherent rationale for integrating innate immune priming, personalized neoantigen targeting, BBB-penetrating delivery, and checkpoint blockade in GBM. The logic of that integration is straightforward: address deficient priming, restricted CNS delivery, and local immunosuppression in parallel rather than sequentially. What the literature does not establish is whether this logic survives the interaction effects, delivery constraints, and manufacturing burdens introduced by combining these components in a single translational program.

The contribution of this manuscript is therefore organizational and critical rather than empirical. It assembles a dispersed literature into one mechanistic framework while preserving the distinction between reported findings and analytical inference; it separates peripheral immune priming from intracranial immune modulation, which have different delivery requirements and are frequently conflated; and it identifies the specific empirical gaps that separate this class of proposal from investigational feasibility. It does not establish novelty relative to existing RNA-based glioma immunotherapy programs, and Section 2.6 (Relationship to Existing RNA-Based GBM Programs) states that explicitly.

### The Hypermutation Paradox: Candidate Burden Is Not Immunotherapy Susceptibility

Any neoantigen-directed strategy in GBM must confront a tension in the existing evidence. The intuitive move is to prioritize tumors with the highest mutational burden, on the reasoning that they present the most candidate targets. The clinical evidence points the other way.

Touat et al. reported that mismatch repair (MMR)-deficient gliomas are characterized by a lack of prominent T-cell infiltrates, extensive intratumoral heterogeneity, poor patient survival, and a low rate of response to PD-1 blockade, and demonstrated experimentally that the mutational signature of post-treatment hypermutated gliomas is recapitulated by temozolomide-induced damage in MMR-deficient cells [8]. The tumors carrying the greatest predicted antigenic burden are those in which T-cell-directed immunotherapy has performed worst.

Three considerations bear on whether that result transfers to the intervention class considered here.

First, hypermutation in glioma is not a single biological entity, and its two principal routes appear to carry opposite immunotherapeutic implications. Constitutional biallelic MMR deficiency produces hypermutant glioblastoma that has shown durable responses to PD-1 blockade in reported cases [19], whereas post-treatment, temozolomide-driven hypermutation has not [8]. The mechanistic distinction most often advanced is timing and clonality: alkylator-induced mutations arise late and are substantially subclonal, so the resulting neoepitopes are present in only a fraction of malignant cells and cannot support tumor-wide immune control, whereas constitutional MMR deficiency operates from tumor initiation and yields a correspondingly clonal repertoire. The directionally relevant question for patient selection is therefore not whether a tumor is hypermutated, but how and when it became so.

Second, checkpoint blockade and antigen-directed vaccination are not interchangeable interventions, and a negative result for one does not straightforwardly transfer to the other. Checkpoint inhibition presupposes a pre-existing, suppressed tumor-reactive T-cell population; where T-cell infiltrates are absent, as reported in MMR-deficient gliomas [8], there may be little for checkpoint blockade to disinhibit. A vaccination strategy combined with innate immune priming is directed at a different point in the cascade—generating a response where none exists rather than restoring one that has been suppressed. This is an argument for why the Touat result need not be decisive, not evidence that it is wrong, and it is offered here as an ESL D inference.

Third, and against the preceding point: the subclonality problem is not solved by changing modality. A vaccine directed at subclonal neoepitopes faces the same arithmetic of incomplete tumor coverage as a T-cell response raised against them by any other means. If the dominant obstacle in post-treatment hypermutated glioma is that its neoepitopes are present in a minority of tumor cells, no delivery or priming improvement addresses it.

> **A testable reformulation (KI-6).** Predicted neoantigen burden alone is unlikely to identify glioma strata susceptible to antigen-directed immunotherapy. Clonality, timing of mutation acquisition, antigen-presentation competence, and mutational provenance may together be more informative than burden, and hypermutated GBM may exhibit increased candidate antigen *quantity* without corresponding increases in antigen *quality*, clonality, or therapeutic susceptibility.
>
> This is computationally testable using public data. A suitable analysis would estimate candidate epitope yield *per evaluated mutation*—rather than per tumor—across molecularly defined strata, conditioning on mutational signature, clonality, patient-specific HLA genotype, and transcript expression. A null result would be informative: it would indicate that mutational burden is a poor proxy for antigenic quality in glioma, and would argue against burden-based enrollment criteria for neoantigen vaccine trials. The author intends to pursue this analysis separately; it is not reported here.

### Remaining Constraints

Several limits remain central. The integrated construct analyzed here has not been tested in human GBM. The delivery arm remains constrained by the lack of direct evidence for therapeutically meaningful mRNA-LNP transport into GBM parenchyma in patients, and by unresolved questions about which cell types a BBB-crossing formulation would transfect. The antigen arm remains constrained by low mutational burden in much of GBM, by the exclusion of MHC class II-restricted targets from class I-focused selection strategies, and by the clonality considerations above. The immune-modulation arm remains constrained by uncertainty regarding dose, sequence, and timing, and by the possibility that innate activation and sustained mRNA expression are in direct tension.

The current clinical literature provides useful but incomplete analogies. Personalized neoantigen vaccines, dendritic-cell approaches [20], ultrasound BBB-disruption programs, and innate RNA immunotherapy platforms each address parts of the problem, but none validates the integrated construct considered here. Their partial successes and limitations should be read as boundary-setting precedents rather than cumulative proof.

## Framework Limitations and Author’s Perspective

> **Why this is not a therapeutic proposal.** This manuscript does not specify a deployable construct, dose, treatment schedule, or patient-selection framework for clinical use. It synthesizes published mechanistic literature and identifies the evidentiary distance between that literature and any real translational program. Nothing here should be read as clinical guidance, development-ready design, or regulatory documentation.

### Methodological Limitations

First, the integrated mechanism remains unvalidated. Individual components have preclinical or early clinical support, but their combined behavior in GBM is unknown and could prove antagonistic rather than synergistic.

Second, much of the cited translational logic relies on extrapolation from non-GBM settings or from GBM-adjacent but non-identical interventions. GBM’s immune environment, BBB constraints, and generally low mutational burden may narrow the relevance of those analogies.

Third, this is a selective narrative synthesis, not a systematic review. Source selection reflects the author’s mechanistic framing, and a differently framed search would surface a different evidence base.

Fourth, the bibliography is small relative to the breadth of domains addressed—antigen prediction, glioma molecular classification, innate immunity, LNP delivery, ultrasound physics, checkpoint blockade, and clinical vaccination. Readers should treat the citation base as illustrative of each mechanism rather than exhaustive of it.

Fifth, publication bias remains a structural concern. Positive preclinical and translational studies are more likely to appear in the accessible literature than negative or inconclusive programs, particularly for complex immunotherapy platforms.

### Author Perspective and Technical Uncertainty

The author is a clinical laboratory scientist, not a clinical investigator, formulation scientist, neuro-oncologist, or regulatory specialist. That matters here because the manuscript addresses a problem domain in which practical feasibility depends on tacit knowledge only partially visible in the published record. This synthesis can organize evidence, identify mechanistic intersections, and generate hypotheses. It cannot adjudicate formulation feasibility, manufacturing robustness, regulatory classification, or clinical-operational viability.

Several technical uncertainties remain especially important:

1.  **Co-formulation stability:** whether the innate and antigenic components can be co-formulated in a stable LNP without unfavorable charge or payload interactions.

2.  **Innate/expression tension:** whether innate activation sufficient to prime adaptive immunity also suppresses translation of the therapeutic mRNA it is co-delivered with.

3.  **Peptide-conjugation effects:** whether covalent targeting-peptide attachment preserves LNP circulation behavior and endosomal escape, and which cell types are ultimately transfected.

4.  **Ultrasound coverage and edema constraint:** the fraction of relevant GBM volume that can be safely exposed to repeated opening. The published human experience uses an implanted 11.5 mm single-element emitter [7]; whether adequate coverage of a diffusely infiltrative tumor is achievable, by that or any other configuration, is unresolved.

5.  **Antigen clonality:** whether candidate neoepitopes in any given tumor are clonal enough to support tumor-wide immune control.

These are not minor implementation details; they are decisive uncertainties for any translational program of this type.

### Claims Boundary

> **What this manuscript supports.** A literature-based mechanistic rationale for considering integrated immune priming, personalized neoantigen targeting, BBB-focused delivery, and checkpoint modulation within one analytical framework. An explicit account of which components are evidenced, which are inferred, and which are speculative. Identification of the empirical gaps separating this class of proposal from investigational feasibility.
>
> **What this manuscript does not support.** Efficacy claims in human GBM. Claims of successful mRNA-LNP delivery across the BBB at therapeutically meaningful concentrations in patients. Claims of novelty relative to existing RNA-based glioma immunotherapy programs. Any patient-selection or treatment recommendation.

## Conclusion

Glioblastoma remains a setting in which mechanistic plausibility has repeatedly failed to translate into reproducible clinical benefit. The literature reviewed here supports the view that this failure is not attributable to a single obstacle, but to the simultaneous interaction of weak immune priming, constrained CNS delivery, and profound local immunosuppression. That is the central rationale for analyzing integrated rather than single-modality approaches.

This manuscript establishes two points. First, the cited literature supports a mechanistically coherent rationale for integrating innate immune priming, personalized neoantigen targeting, BBB-focused delivery, and checkpoint modulation in GBM, with the evidentiary status of each component stated explicitly. Second, the principal unresolved questions are identifiable and specific: whether mRNA-LNP payloads reach GBM parenchyma at therapeutically meaningful concentrations; whether innate activation and sustained mRNA expression are compatible in a single formulation; and whether candidate neoepitopes in GBM are clonal enough to support tumor-wide immune control.

This manuscript does not establish efficacy of any component combination in human GBM, does not establish therapeutically meaningful BBB delivery of mRNA-LNP payloads in patients, and does not establish novelty relative to existing RNA-based glioma immunotherapy programs.

A final observation bears on how this class of proposal should be evaluated. The intuition that tumors with more mutations make better vaccine candidates is not supported by the clinical evidence in glioma, and may be inverted by it. Until the relationship between mutational burden, antigen clonality, and therapeutic susceptibility is resolved, burden-based patient selection for neoantigen vaccination in GBM should be regarded as an untested assumption rather than a design principle.

## Appendix A: Literature Search Documentation

### A.1 What this appendix does and does not document

The searches below were executed on 26 October 2026 in support of this version of the manuscript. They are reported so that a reader can reproduce the candidate record set and judge the breadth of literature from which sources were drawn.

They are not a reconstruction of the searches conducted during preparation of earlier versions. Those were performed over an extended period without a contemporaneous search log, and are not recoverable. Presenting the searches below as though they documented that earlier process would be inaccurate, and this appendix does not do so.

### A.2 Search parameters

- **Database:** PubMed (NCBI E-utilities, `esearch`)

- **Date of execution:** 26 October 2026

- **Publication date range:** 1 January 2015 to 26 October 2026

- **Language filter:** English

- **No filters applied for:** article type, study design, species, or journal

### A.3 Queries and record counts

|     | **Domain**                                | **Query**                                                     | **Records** |
|:---:|:------------------------------------------|:--------------------------------------------------------------|------------:|
|  A  | GBM immunotherapy                         | `glioblastoma AND immunotherapy`                              |       4,092 |
|  B  | Neoantigen vaccines                       | `(mRNA vaccine) AND neoantigen`                               |         510 |
|  C  | LNP CNS delivery                          | `(lipid nanoparticle) AND (brain delivery)`                   |         770 |
|  D  | Ultrasound BBB                            | `(focused ultrasound) AND (blood-brain barrier)`              |       1,265 |
|  E  | IL-12 mRNA-LNP                            | `(interleukin-12 OR IL-12) AND mRNA AND (lipid nanoparticle)` |          45 |
|  F  | RIG-I agonists                            | `(RIG-I agonist) AND cancer`                                  |         102 |
|  G  | Checkpoint blockade GBM                   | `(checkpoint inhibitor) AND glioblastoma`                     |       1,172 |
|  H  | Glioma hypermutation                      | `glioma AND hypermutation AND immunotherapy`                  |          43 |
|     | **Total records returned (with overlap)** |                                                               |   **7,999** |

PubMed queries and record counts, executed 26 October 2026. Each query was combined with `("2015/01/01"[PDAT] : "2026/10/26"[PDAT]) AND English[LANG]`. Counts are not mutually exclusive; records appear in more than one query.

### A.4 How sources were selected

This is the part of the process that distinguishes a narrative synthesis from a systematic review, and it should be stated plainly rather than implied.

The 7,999 records above were *not* screened. No title-and-abstract screening was performed, no records were formally excluded against pre-specified criteria, and no screening counts exist. The twenty sources cited in this manuscript were selected purposively: identified through targeted searching, citation chaining from key reviews, and prior familiarity with the literature, then retained because each supports a specific mechanistic step in the argument.

The consequences for the reader are concrete:

1.  **Selection is not reproducible from the queries.** Another reader running the same searches would not arrive at the same twenty sources. The queries document the candidate pool, not the path through it.

2.  **The citation base is illustrative, not representative.** Each cited study was chosen because it exemplifies a mechanism. It is not necessarily the strongest, largest, or most recent study addressing that mechanism, and no claim to that effect is made.

3.  **Disconfirming evidence was not systematically sought.** Where this synthesis engages evidence that cuts against its framing—most substantially the hypermutation literature in Section 5.1—that engagement followed from targeted searching rather than from a systematic screen designed to surface it. Other such evidence may exist and remain unaddressed.

4.  **Single reviewer, no protocol.** All searching, selection, and extraction were performed by one author. There was no second reviewer, no pre-registered protocol, and no formal risk-of-bias assessment.

### A.5 Known coverage limitations

PubMed was the sole database queried for this documentation. Embase, Scopus, Web of Science, and the Cochrane Library were not searched, nor were preprint servers, conference proceedings, or trial registries beyond specific records cited in text. Grey literature was not sought. Searches were restricted to English.

Readers should treat the evidence base here as a mechanistically organized selection from a much larger literature, assembled to support an argument, and should weight its claims accordingly.

## Acknowledgments

The author thanks the scientific community for open-access publication practices that enable independent literature synthesis. This work received no institutional funding, grants, or sponsorship. It was conducted independently and outside the scope of the author’s employment. It is not affiliated with, endorsed by, or issued on behalf of any academic, healthcare, pharmaceutical, biotechnology, or regulatory organization. All conclusions, interpretations, and any errors are solely the responsibility of the author.

**Author Contributions:** C.B.G. conducted the literature review and synthesis, created the figures, drafted the manuscript, and is solely responsible for the final content.

**Data Availability:** This manuscript is a literature synthesis and reports no original data. All cited sources are publicly available through their respective publishers. The LaTeX source and figure files for this manuscript are available at [github.com/collingeorge/gbm-hybrid-mrna-framework](github.com/collingeorge/gbm-hybrid-mrna-framework).

**Funding:** None.

**Conflicts of Interest:** The author declares no conflicts of interest.

**Ethical Statement:** This work represents conceptual synthesis of published literature. It did not involve human subjects research, animal research, patient data collection, or activities requiring institutional review.

**Version history:** Version 11 removes the computational neoantigen analysis presented in earlier versions, together with its associated figures and claims. That analysis is being independently reconstructed and will be reported separately.

## References

1.  Michael Lim, Yuanxuan Xia, Chetan Bettegowda, and Michael Weller. Current state of immunotherapy for glioblastoma. *Nature Reviews Clinical Oncology*, 15(7):422–442, 2018.

2.  David A Reardon, Alba A Brandes, Antonio Omuro, Paul Mulholland, Michael Lim, Antje Wick, Joachim Baehring, Manmeet S Ahluwalia, Patrick Roth, Oliver Bähr, Surasak Phuphanich, Juan Manuel Sepulveda, Paul De Souza, Solmaz Sahebjam, Michael Carleton, Kay Tatsuoka, Corina Taitt, Ricardo Zwirtes, John Sampson, and Michael Weller. Effect of nivolumab vs bevacizumab in patients with recurrent glioblastoma: The CheckMate 143 phase 3 randomized clinical trial. *JAMA Oncology*, 6(7):1003–1010, 2020.

3.  Sayali Onkar, Cansu Cimen Bozkus, Mansi Saxena, and Nina Bhardwaj. Pipe dream to pipeline: Journey of cancer vaccines and the road ahead. *Cell Reports Medicine*, 7(2):102575, 2026.

4.  Jin-Qing Liu, Chengxiang Zhang, Xinfu Zhang, Jingyue Yan, Chunxi Zeng, Fatemeh Talebian, Kimberly Lynch, Weiyu Zhao, Xucheng Hou, Shi Du, Diana D Kang, Binbin Deng, David W McComb, Xue-Feng Bai, and Yizhou Dong. Intratumoral delivery of IL-12 and IL-27 mRNA using lipid nanoparticles for cancer immunotherapy. *Journal of Controlled Release*, 345:306–313, 2022.

5.  Rachid Ammi, Jorrit De Waele, Yannick Willemen, Ilse Van Brussel, Dorien M Schrijvers, Eva Lion, and Evelien L J Smits. Poly(I:C) as cancer vaccine adjuvant: knocking on the door of medical breakthroughs. *Pharmacology & Therapeutics*, 146(2):120–131, 2015.

6.  Emily L Han, Sophia Tang, Dongyoon Kim, Amanda M Murray, Kelsey L Swingle, Alex G Hamilton, Kaitlin Mrksich, Marshall S Padilla, Rohan Palanki, Jacqueline J Li, and Michael J Mitchell. Peptide-functionalized lipid nanoparticles for targeted systemic mRNA delivery to the brain. *Nano Letters*, 25(2):800–810, 2025.

7.  Ahmed Idbaih, Michael Canney, Lisa Belin, Carole Desseaux, Alexandre Vignot, Guillaume Bouchoux, Nicolas Asquier, Bruno Law-Ye, Delphine Leclercq, Anne Bissery, Yann De Rycke, Clementine Trosch, Laurent Capelle, Marc Sanson, Khe Hoang-Xuan, Caroline Dehais, Caroline Houillier, Florence Laigle-Donadey, Bertrand Mathon, Arthur André, Cyril Lafon, Jean-Yves Chapelon, Jean-Yves Delattre, and Alexandre Carpentier. Safety and feasibility of repeated and transient blood–brain barrier disruption by pulsed ultrasound in patients with recurrent glioblastoma. *Clinical Cancer Research*, 25(13):3793–3801, 2019.

8.  Mehdi Touat, Yvonne Y Li, Adam N Boynton, et al. Mechanisms and therapeutic implications of hypermutation in gliomas. *Nature*, 580(7804):517–523, 2020.

9.  Elias J Sayour, Adam Grippin, Gabriel De Leon, Brian Stover, Maryam Rahman, Aida Karachi, Brandon Wummer, Ginger Moore, Paul Castillo-Caro, Kristianna Fredenburg, Matthew R Sarkisian, Jianping Huang, Loic P Deleyrolle, Bikash Sahay, Sheila Carrera-Justiz, Hector R Mendez-Gomez, and Duane A Mitchell. Personalized tumor RNA loaded lipid-nanoparticles prime the systemic and intratumoral milieu for response to cancer immunotherapy. *Nano Letters*, 18(10):6195–6206, 2018.

10. Derin B Keskin, Annabelle J Anandappa, Jing Sun, et al. Neoantigen vaccine generates intratumoral T cell responses in phase Ib glioblastoma trial. *Nature*, 565(7738):234–239, 2019.

11. Pauline Latzer, Henning Zelba, Florian Battke, Annekathrin Reinhardt, Borong Shao, Oliver Bartsch, Armin Rabsteyn, Johannes Harter, Martin Schulze, Thomas Okech, Alexander Golf, Christina Kyzirakos-Feger, Simone Kayser, Natalia Pieper, Magdalena Feldhahn, Julian Wünsche, Christian Seitz, Dirk Hadaschik, Claus Garbe, Till-Karsten Hauser, Christian la Fougère, Dirk Biskup, Dawn Brooke, David Parker, Uwe M Martens, Gerald Illerhaus, Deborah T Blumenthal, Ryan Merrell, Luisa Sánchez Lorenzo, Máté Hidvégi, Paula de Robles, Sied Kebir, William W Li, Vincent W Li, Matthew Williams, Alexandra M Miller, Santosh Kesari, Michael Castro, Annick Desjardins, David M Ashley, Henry S Friedman, Patrick Y Wen, Elisabeth C Neil, Fabio M Iwamoto, Bence Sipos, Karsten Geletneky, Lars Zender, Martin Glas, David A Reardon, and Saskia Biskup. A real-world observation of patients with glioblastoma treated with a personalized peptide vaccine. *Nature Communications*, 15:6870, 2024.

12. Norbert Hilf, Sabrina Kuttruff-Coqui, Katrin Frenzel, Valesca Bukur, Stefan Stevanović, Cécile Gouttefangeas, Michael Platten, Ghazaleh Tabatabai, Valerie Dutoit, Sjoerd H van der Burg, Per thor Straten, Francisco Martínez-Ricarte, Berta Ponsati, Hideho Okada, Ulrik Lassen, Arie Admon, Christian H Ottensmeier, Alexander Ulges, Sebastian Kreiter, Andreas von Deimling, Marco Skardelly, Denis Migliorini, Judith R Kroep, Manja Idorn, Jordi Rodon, Jordi Piró, Hans S Poulsen, Bracha Shraibman, Katy McCann, Regina Mendrzyk, Martin Löwer, Monika Stieglbauer, Cedrik M Britten, David Capper, Marij J P Welters, Juan Sahuquillo, Katharina Kiesel, Evelyna Derhovanessian, Elisa Rusch, Lukas Bunse, Colette Song, Sandra Heesch, Claudia Wagner, Alexandra Kemmer-Brück, Jörg Ludwig, John C Castle, Oliver Schoor, Arbel D Tadmor, Edward Green, Jens Fritsche, Miriam Meyer, Nina Pawlowski, Sonja Dorner, Franziska Hoffgaard, Bernhard Rößler, Dominik Maurer, Toni Weinschenk, Carsten Reinhardt, Christoph Huber, Hans-Georg Rammensee, Harpreet Singh-Jasuja, Ugur Sahin, Pierre-Yves Dietrich, and Wolfgang Wick. Actively personalized vaccination trial for newly diagnosed glioblastoma. *Nature*, 565(7738):240–245, 2019.

13. Emily A R Garfinkle, Renzo Perales-Linares, Ryan C Gimple, et al. Adjuvant personalized multivalent neoantigen DNA vaccination for MGMT unmethylated glioblastoma: a phase 1 trial. *Nature Cancer*, 7(7):1064–1079, 2026.

14. Manmeet S Ahluwalia, David A Reardon, Andrew P Abad, et al. Phase IIa study of SurVaxM plus adjuvant temozolomide for newly diagnosed glioblastoma. *Journal of Clinical Oncology*, 41(7):1453–1465, 2023.

15. Luis A Rojas, Zachary Sethna, Kevin C Soares, et al. Personalized RNA neoantigen vaccines stimulate T cells in pancreatic cancer. *Nature*, 618(7963):144–150, 2023.

16. Michael Platten, Lukas Bunse, Antje Wick, et al. A vaccine targeting mutant IDH1 in newly diagnosed glioma. *Nature*, 592(7854):463–468, 2021.

17. Hector R Mendez-Gomez, Anna DeVries, Paul Castillo, Christina von Roemeling, Sadeem Qdaisat, Brian D Stover, Chao Xie, Frances Weidert, Chong Zhao, Rachel Moor, Ruixuan Liu, Dhruvkumar Soni, Elizabeth Ogando-Rivas, Jonathan Chardon-Robles, James McGuiness, Dingpeng Zhang, Michael C Chung, Christiano Marconi, Stephen Michel, Arnav Barpujari, Gabriel W Jobin, Nagheme Thomas, Xiaojie Ma, Yodarlynis Campaneria, Adam Grippin, Aida Karachi, Derek Li, Bikash Sahay, Leighton Elliott, Timothy P Foster, Kirsten E Coleman, Rowan J Milner, W Gregory Sawyer, John A Ligon, Eugenio Simon, Brian Cleaver, Kristine Wynne, Marcia Hodik, Annette M Molinaro, Juan Guan, Patrick Kellish, Andria Doty, Ji-Hyun Lee, Tara Massini, Jesse L Kresak, Jianping Huang, Eugene I Hwang, Cassie Kline, Sheila Carrera-Justiz, Maryam Rahman, Sebastian Gatica, Sabine Mueller, Michael Prados, Ashley P Ghiaseddin, Natalie L Silver, Duane A Mitchell, and Elias J Sayour. RNA aggregates harness the danger response for potent cancer immunotherapy. *Cell*, 187(10):2521–2535.e21, 2024.

18. Ugur Sahin, Petra Oehm, Evelyna Derhovanessian, et al. An RNA vaccine drives immunity in checkpoint-inhibitor-treated melanoma. *Nature*, 585(7823):107–112, 2020.

19. Eric Bouffet, Valérie Larouche, Brittany B Campbell, et al. Immune checkpoint inhibition for hypermutant glioblastoma multiforme resulting from germline biallelic mismatch repair deficiency. *Journal of Clinical Oncology*, 34(19):2206–2211, 2016.

20. Linda M Liau, Keyoumars Ashkan, Steven Brem, Jian L Campian, John E Trusheim, Fabio M Iwamoto, David D Tran, George Ansstas, Charles S Cobbs, Jason A Heth, Michael E Salacz, Stacy D’Andre, Robert D Aiken, Yaron A Moshel, Joo Y Nam, Clement P Pillainayagam, Stephanie A Wagner, Kevin A Walter, Rekha Chaudhary, Samuel A Goldlust, Ian Y Lee, Daniela A Bota, Heinrich Elinzano, Jai Grewal, Kevin Lillehei, Tom Mikkelsen, Tobias Walbert, Steven Abram, Andrew J Brenner, Matthew G Ewend, Simon Khagi, Darren S Lovick, Jana Portnow, Lyndon Kim, William G Loudon, Nina L Martinez, Reid C Thompson, David E Avigan, Karen L Fink, Francois J Geoffroy, Pierre Giglio, Oleg Gligich, Dietmar Krex, Scott M Lindhorst, Jose Lutzky, Hans-Jörg Meisel, Minou Nadji-Ohl, Lhagva Sanchin, Andrew Sloan, Lynne P Taylor, John K Wu, Erin M Dunbar, Arnold B Etame, Santosh Kesari, David Mathieu, David E Piccioni, David S Baskin, Michel Lacroix, Stacey A May, Pamela Z New, Timothy J Pluard, Steven A Toms, Vera Tse, Suraya Peak, John L Villano, James D Battiste, Paul J Mulholland, Michael L Pearlman, Kevin Petrecca, Michael Schulder, Robert M Prins, Andrew L Boynton, and Marnix L Bosch. Association of autologous tumor lysate-loaded dendritic cell vaccination with extension of survival among patients with newly diagnosed and recurrent glioblastoma. *JAMA Oncology*, 9(1):112–121, 2023.
