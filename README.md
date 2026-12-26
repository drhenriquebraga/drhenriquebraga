# Henrique Braga

I'm a board-certified radiation oncologist in Brazil focused on medical AI training and evaluation.

I review AI-generated contours on CT and MRI and evaluate clinical reasoning in large language models (LLMs). When a model makes a mistake, I explain what it missed, why it matters for treatment planning and how to correct it.

[LinkedIn](https://www.linkedin.com/in/henriquefbraga/?locale=en-US) · [X @radioterapiabr](https://x.com/radioterapiabr) · [Professional website](https://drhenriquebraga.com.br/) · [YouTube](https://www.youtube.com/@podirradiar)

**Instagram** · [@radioterapia.ai](https://www.instagram.com/radioterapia.ai/) · [@radioterapiabr](https://www.instagram.com/radioterapiabr/) · [@podirradiar](https://www.instagram.com/podirradiar/)

## Professional background

- **Clinical leadership** — Regional Radiotherapy Coordinator (Head of Radiation Oncology) at Rede Américas in Rio de Janeiro. I lead peer review of contours and treatment plans. I previously served as Regional Medical Coordinator for Radiotherapy at Grupo Oncoclínicas, overseeing three radiotherapy units in Rio de Janeiro.
- **Contouring and treatment planning** — I review target volumes (GTV, CTV and PTV) and organs at risk (OARs) for IMRT, VMAT, SRS and SBRT. My main areas include head and neck, CNS, lung and prostate cancers.
- **AI model evaluation** — I check auto-segmentation results against anatomical landmarks and review LLM responses for clinical accuracy, patient safety and adherence to guidelines.
- **Training** — Medical degree at the University of São Paulo (FMUSP), residencies in Internal Medicine and Radiation Oncology at Hospital das Clínicas da FMUSP, and an observership at The Johns Hopkins Hospital, Baltimore.
- **Selected research** — [MRI of treated brain metastases](https://doi.org/10.1007/s00234-014-1344-0) and [clinical target volumes in glioblastoma](https://doi.org/10.1016/j.prro.2013.01.112) (abstract).

<details>
<summary>Credentials, clinical systems and programming</summary>

- **Board certification** — Sociedade Brasileira de Radioterapia and Associação Médica Brasileira.
- **Registrations** — CREMESP 129263 · CREMERJ 52-0111804-8 · RQE-SP 54873 · RQE-RJ 31440 · CNEN CB-8319.
- **Clinical platforms** — Varian Eclipse and ARIA, Elekta Monaco and MOSAIQ.
- **Programming** — I started automating charting and billing in VBA at Hospital Heliópolis in São Paulo in 2014. I now use Python, Kotlin, PowerShell and JavaScript with AI coding assistants.

</details>

## [Local Suite](https://github.com/drhenriquebraga/local-suite)

I built Local Suite to compare how different AI models contour the same anatomy on CT and MRI. It runs third-party models locally on Windows. All contours are drafts for physician review.

- **ContourLab** shows how AI can support contouring in radiotherapy. I combined open-source segmentation models with my own post-processing code to delineate structures on CT and MRI across a wide range of anatomical sites. ContourLab exports draft contours as DICOM RTSTRUCT files for physician review.
- **Click AI Segmentation** in Click AI Studio uses NVIDIA’s [NV-Segment-CT](https://huggingface.co/nvidia/NV-Segment-CT) to quickly draft 3D contours on CT. I click to mark what the model should include or exclude.
- **DicomBridge** detects and converts DICOM formats that can prevent a study from loading in a treatment planning system.
- **Nidus RT** shows how outlines drawn from two different angles intersect in 3D.
- **THE FORGE** prepares CT datasets for training medical image segmentation models.
- **3D Printed Bolus** creates draft STL models of custom boluses, molds and surface brachytherapy applicators.
- **Lung RT** drafts lung nodule contours and helps researchers study respiratory motion on 4D CT.
- **NeuroRT** uses brain MRI segmentation to study target delineation for central nervous system (CNS) tumors. Physicians can review draft contours of gliomas, meningiomas and brain metastases.

## [PRV LAD Coronary](https://github.com/drhenriquebraga/prv-lad-coronary)

The left anterior descending coronary artery can be difficult to trace on non-contrast planning CT. I use cardiac chamber masks from MOOSE and a pericardium mask from TotalSegmentator to estimate its course and draft a planning risk volume (PRV) for physician review.

## [PhotoID RT](https://github.com/drhenriquebraga/photoid-rt)

I built this Android app so a radiotherapy team can review simulation photos at the treatment unit. It groups photos by setup category and generates a PDF positioning sheet with a Time-Out page.

## <a href="https://radioterapia.ai/" target="_blank" rel="noopener noreferrer">Radioterapia.ai ↗</a>

I conceived **Radioterapia.ai**, a community hub where radiotherapy teams share the tools they build. I design the clinical AI agents and develop applications. Medical physicist Lucas Brito works on the platform architecture and physics scripts.

[Expert mode for healthcare professionals](https://radioterapia.ai/expert) · [Information for patients and families](https://radioterapia.ai/patient)

### Designing clinical reasoning for LLMs in radiation oncology

My prompt engineering work starts with the clinical role of each agent. I specify what it should check, what information it needs and when it should defer to a physician. For example, a peer reviewer checks a proposed plan against the available evidence and flags missing information. A virtual tumor board brings different specialties into the same case discussion.

The 16 skills cover four areas of radiation oncology.

- **Case review** — Simulated peer review, multidisciplinary tumor boards and searches for new evidence in PubMed.
- **Treatment planning** — Target delineation guidelines, organ-at-risk dose constraints and BED/EQD2 calculations for comparing fractionation schedules.
- **Clinical documentation** — Consultation transcription, initial radiotherapy and medical oncology notes, nursing notes, nutrition assessments and discharge summaries.
- **Patient communication and billing** — Patient guides, consent forms, prior authorization requests with supporting rationale and fee comparisons.

### Applications on the hub

Alongside [Local Suite](https://github.com/drhenriquebraga/local-suite) and [PhotoID RT](https://github.com/drhenriquebraga/photoid-rt), I published these tools.

- **ScoreHub RT** brings together 54 clinical scores, 34 staging systems, dose constraints and drug information.
- **[POP de Elite](https://github.com/drhenriquebraga/Pop-de-Elite)** drafts and reviews standard operating procedures, protocols and checklists.
- **MiyAgi Diagram** turns a written description, voice recording or photo of a process into a BPMN flowchart.
- **DeFace RT DICOM** masks facial features on head CT and MRI scans and cleans DICOM headers. **DeFace RT Data** pseudonymizes text and spreadsheets in the browser.

### Teaching, research and games

- **[DoseMaster AI-Quiz](https://github.com/drhenriquebraga/dosemaster-ai-quiz)** uses AI to draft radiotherapy questions, answers and explanations. Its algorithm selects questions by profession and balances difficulty and answer positions. The GitHub dataset includes 3,132 original questions in Brazilian Portuguese and 23,032 translations. Spanish covers the full bank and ten other languages have partial coverage.
- **Revisor de Literatura** helps find papers, compile a bibliography and draft a manuscript.
- **Fábrica de Slides** turns a scientific outline into a presentation with **Estúdio Expresso** or **Toque Humano**. The hub also supports image generation from curated prompts.
- **Oficina** offers six tracks with an AI tutor covering auto-contouring, data security, Brazil’s LGPD, informed consent for AI, CFM Resolution 2454 and 3D-printed brachytherapy applicators.
- **Radioterapia Arcade** includes **Anatomo Arcade** for cross-sectional anatomy and **[Orbital Hospital](https://virtual-linac.henriquebraga.workers.dev/_latest/)**, a 3D hospital where visitors explore **Care Path** and professionals play **Therapy Quest**.

## Writing on Instagram

On [@radioterapia.ai](https://www.instagram.com/radioterapia.ai/), I write about AI in radiotherapy. **THE RADAR** is one of my recurring series, highlighting tools, models and datasets from other developers.

Each project has its own scope, license and usage conditions. These tools do not replace professional judgment. AI outputs are drafts for physician review. Read the warnings in each repository before use.
