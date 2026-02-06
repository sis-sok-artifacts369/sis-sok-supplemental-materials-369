README.txt
===========

Title: Supplemental Materials for
       "A Systematization of Knowledge on the Cybersecurity of Safety Instrumented Systems"

Authors: Anonymous (for double-blind review)
Conference: USENIX Security Symposium

Overview
--------
This archive contains the supplemental materials supporting the Systematization
of Knowledge (SoK) presented in the accompanying paper. The materials provide
transparency into the literature review process, data extraction, and taxonomy
mapping used in the analysis.

All materials are provided in anonymized form and were available at submission time
in accordance with the USENIX Security open science policy.

Contents
--------
The archive contains the following items:

1. Sok_Supplemental_Materials.xlsx
   --------------------------------
   This Excel file is the primary consolidated dataset used in the SoK analysis.
   It contains multiple worksheets, including:

   - Corpus_Overview:
     List of all included sources (peer-reviewed papers, practitioner talks,
     and white papers), with assigned IDs (PR, ST, WP).

   - Taxonomy_Mapping:
     Source-by-source mapping of each study to the SIS cybersecurity taxonomy
     dimensions, including targeted components, lifecycle stages, attack and
     defense characteristics, safety impact, and evidence type.

   - Attacks:
     Extracted data on reported attack methods, assumptions, and safety-relevant
     impacts.

   - Defenses:
     Extracted data on preventive, detective, and recovery mechanisms, including
     deployability constraints.

   - Risk_and_Design:
     Data related to risk assessment, threat modelling, and integration with
     functional safety concepts.

   - Tools:
     Inventory and classification of publicly reported tools supporting SIS
     cybersecurity analysis and assurance.

2. Data_Extraction_Files/
   -----------------------
   This directory contains individual Word documents corresponding to each source
   in the final corpus.

   Each file documents the structured data extraction performed for that source,
   following a predefined template. These files represent intermediate artifacts
   created prior to consolidation into the Excel workbook and are provided to
   support auditability and traceability of the review process.

3. README.txt
   -----------
   This file.

Methodological Notes
--------------------
- All data were extracted manually by the authors following a structured and
  repeatable extraction template aligned with the SIS architecture and lifecycle
  model described in the paper.

- The Excel workbook represents the authoritative version of the dataset used for
  analysis, figures, tables, and taxonomy construction.

- The expanded taxonomy table included in the paper appendix was generated directly
  from the consolidated Excel data.

Ethical and Safety Considerations
---------------------------------
This SoK is based exclusively on publicly available sources. The supplemental
materials do not include personal data, proprietary information, exploit code,
or step-by-step attack instructions. No experiments were conducted on operational
systems as part of this work.

Availability and Review
-----------------------
These materials are provided to support the review process and reproducibility
assessment. For the camera-ready version, the authors commit to maintaining public
availability of the artifacts in accordance with USENIX Security artifact policies.

Contact
-------
For questions during the review process, please use the official conference
communication channels.
