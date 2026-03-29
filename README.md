# Delphi Consensus on LLM Integration for Non-Technical Skills Training in Healthcare Simulation

**Supplementary Materials and Implementation Toolkit**

## Authors

Matthew Pears, Stephen R. Payne, Karan Wadhwa, Chandra Shekhar Biyani

## Study Description

This repository contains the supplementary materials, data, and implementation toolkit for a three-round modified Delphi study that established international expert consensus on integrating large language models (LLMs) into non-technical skills (NTS) training within healthcare simulation. An international panel of 54 experts from 24 countries spanning simulation, medical education, clinical practice, and artificial intelligence participated across three iterative rounds (July 2025 -- January 2026). The study produced a 23-statement consensus framework covering safety and ethics, quality and evidence, governance, implementation, and education and curriculum, with 21 of 23 statements reaching consensus (median >= 4.0, IQR <= 1.0) and the remaining two retained by panel vote.

## Repository Structure

```
/
+-- README.md                          # This file
+-- data/                              # Anonymised study data (3 rounds)
|   +-- Processed_Round1_Delphi_Study.csv
|   +-- Processed_Round2_Delphi_Study.csv
|   +-- Processed_Round3_Delphi_Study.csv
+-- figures/                           # Manuscript figures and tables
|   +-- Figure_1_Delphi_Flow_Diagram.png
|   +-- Figure_2_Consensus_Results_Dashboard.png
|   +-- Figure_3_Demographics_Panel.png
|   +-- Figure_4_Round3_Preference_Summary.png
|   +-- Table_1_Demographics.png
|   +-- Table_2_Consensus_Results.png
+-- implementation-toolkit/            # 23 standalone implementation documents
|   +-- README.md
|   +-- Statement_01 ... Statement_23 (.docx)
+-- supplementary/                     # Supplementary appendix and reporting checklist
    +-- Supplementary_Appendix_v2.docx
    +-- CREDES_Checklist.docx
```

## Data

The `data/` folder contains anonymised, processed data from all three Delphi rounds:

| File | Description | Participants |
|------|-------------|:------------:|
| `Processed_Round1_Delphi_Study.csv` | **Round 1 -- Qualitative Exploration.** Demographics, open-ended responses on opportunities and challenges for LLM-NTS integration, importance ratings for NTS domains and best-practice themes, and free-text recommendations. Used to generate the 23 draft consensus statements. | 54 |
| `Processed_Round2_Delphi_Study.csv` | **Round 2 -- Consensus Rating.** 5-point Likert-scale agreement scores (1 = Strongly Disagree, 5 = Strongly Agree) and optional comments for each of the 23 statements. Consensus defined as median >= 4.0 and IQR <= 1.0. | 41 |
| `Processed_Round3_Delphi_Study.csv` | **Round 3 -- Wording Refinement.** Preference votes (Original / Refined / Both Acceptable / Remove) for each statement, advisory comments, and optional panellist identification for the collaborators list. Retention threshold: >= 75% voted to keep (Original + Refined + Both). | 41 |

## Figures

| File | Description |
|------|-------------|
| `Figure_1_Delphi_Flow_Diagram.png` | Study flow diagram showing recruitment, participation, attrition, and consensus outcomes across all three rounds. |
| `Figure_2_Consensus_Results_Dashboard.png` | Three-panel dashboard: (A) all 23 statements ranked by mean Likert score with agreement percentages, (B) consensus rates and mean agreement by thematic category, (C) Round 3 wording preferences sorted by refined-version adoption. |
| `Figure_3_Demographics_Panel.png` | Four-panel demographics overview: geographic region, professional role, NTS experience level, and AI/LLM experience level (n = 54). |
| `Figure_4_Round3_Preference_Summary.png` | Stacked horizontal bar chart showing the distribution of Round 3 preference votes (Refined, Both Acceptable, Original, Remove) for all 23 statements with the 75% retention threshold marked. |
| `Table_1_Demographics.png` | Detailed participant demographics table. |
| `Table_2_Consensus_Results.png` | Full consensus results table for all 23 statements including median, IQR, mean, agreement percentage, and consensus status. |

## Implementation Toolkit

The `implementation-toolkit/` folder contains 23 standalone implementation documents (approximately 3,000--4,500 words each), one for each consensus statement. These documents are designed to serve as practical, immediately actionable resources for educators, simulation centres, and institutions seeking to implement the consensus recommendations.

Each document follows a consistent structure:

- **Quick Reference Card** -- One-page summary with key actions, timeline, and resource requirements
- **Executive Summary** -- Concise overview of the statement and its implications
- **Why This Matters** -- Evidence-based rationale and context
- **Implementation Guidance** -- Phased approach with concrete steps, from foundational through advanced
- **Quality Metrics and Assessment** -- Indicators for measuring implementation success
- **Consequences of Non-Implementation** -- Risks and impacts of inaction
- **Resources and References** -- Curated supporting materials

See the [implementation-toolkit/README.md](implementation-toolkit/README.md) for a full listing of all 23 documents and their corresponding statements.

## Supplementary Materials

| File | Description |
|------|-------------|
| `Supplementary_Appendix_v2.docx` | Full supplementary appendix accompanying the manuscript, including extended methods, additional results, and detailed round-by-round analyses. |
| `CREDES_Checklist.docx` | Completed CREDES (Conducting and REporting DElphi Studies) reporting checklist for methodological transparency. |

## Citation

If you use these materials, please cite:

> Pears, M., Payne, S. R., Wadhwa, K., & Biyani, C. S. (2026). International Expert Consensus on Integrating Large Language Models for Non-Technical Skills Training in Healthcare Simulation: A Modified Delphi Study. *[Journal TBD]*. DOI: TBD.

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

## Contact

For questions or correspondence regarding this study, please contact:

**Chandra Shekhar Biyani** -- shekhar.biyani@gmail.com
