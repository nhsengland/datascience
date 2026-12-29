---
title: 'SynStar - A synthetic data generation framework'
summary: 'Making realistic synthetic NHS data quicker to find, create and use, so data scientists can start building before they have access to real patient data'
origin: 'NHSE'
tags: ['LLM', 'SYNTHETIC-DATA', 'PYTHON', 'COMPLETE']
---
![Three levels of synthetic data fidelity. Low fidelity has the right tables, columns, formats and code values, is built from the data specification, and is good for building and testing pipelines. Medium fidelity has realistic relationships between fields and linked tables, is built from published statistics and clinical guidelines, and is good for prototypes, demos and training. High fidelity has been validated against real data, including privacy and fairness, and is good for assurance and fairness testing. Low and medium fidelity use no real data, so governance is lighter; high fidelity uses real data, so governance is more comprehensive.](../images/synstar_fidelity_levels.svg)
*Figure 1: The three levels of synthetic data fidelity we use, and what each one needs*

Data scientists often need realistic data to build and test their work long before they can access real patient data, which is rightly protected. Approval to use real data can take months, so projects stall or teams make quick, unrealistic test data of their own.

Our team has built synthetic data many times before, including [Artificial HES](https://digital.nhs.uk/services/artificial-data), [SynthVAE](p12_synthvae.md), [NHS Synth](p41_nhssynth.md), the [Generic Patient Simulator](c245_synpath.md), [artificial primary care records](swpclab.md) and [synthetic clinical notes](ds304_synthetic_clinical_notes.md). But it wasn't always clear which approach to use, how realistic the result would be, or what governance it would need.

SynStar brought this work together so that anyone in the team can quickly find or create synthetic data that is good enough for their purpose.

## What we did

- **Took stock** of the team's past synthetic data work and what projects actually need from synthetic data: prototyping, early pipeline testing, assurance, and fairness and bias testing.
- **Defined three levels of fidelity** (Figure 1). Existing frameworks focus on statistical structure; ours also asks whether the data has been proven realistic against real data, including for fairness, bias and rare cases.
- **Wrote practical guidance** on choosing a method, generating data, validating it and the governance each level needs. Synthetic data made without any real data can be shared far more easily than data trained on real records.
- **Built two demonstration datasets**, synthetic maternity data and synthetic NHS 111 and 999 triage data, using [Synthetic Data Skills](https://github.com/nhsengland/synthetic_data_skills), our open-source toolkit for generating and evaluating synthetic healthcare data with an AI coding assistant. Everything we learned went back into the toolkit, so the next dataset is quicker to make.
- **Designed a validation report with traffic-light ratings**, so users can see at a glance what a synthetic dataset does well, where it falls short, and what it shouldn't be used for.

## Results

### Synthetic maternity data (MSDS)

A medium-fidelity synthetic version of the **Maternity Services Data Set (MSDS) v2.0**:

- 20,000 synthetic mothers and 20,344 babies across 30 linked tables (about 1.76 million rows), following the published technical specification
- built **only from published statistics and clinical guidelines**, such as NHS Maternity Statistics, the National Maternity and Perinatal Audit, MBRRACE-UK, ONS birth statistics and NICE guidance, so no real patient data was used at any stage
- **60 automated checks**: 53 green, 7 amber and 0 red, covering structure, links between tables, distributions, clinical rules, clinical coding and fairness
- differences in caesarean section rates between ethnic groups are preserved, as they are in published data:

| Ethnic group | Synthetic | Published (NMPA 2023) |
| ---- | ---- | ---- |
| White | 27.9% | 29% |
| Asian | 34.5% | 32% |
| Black | 38.2% | 34% |
| Mixed | 30.5% | 31% |
| Other | 34.3% | 33% |

This makes the dataset useful for building and testing analysis of maternity outcomes and inequalities before real data is available. It is not a replacement for real data: the [full report](https://github.com/nhsengland/synthetic_data_skills/blob/main/generators/msds_medfi/REPORT.md) sets out its limitations and what it should not be used for.

### Synthetic NHS Pathways triage data

NHS Pathways is the clinical triage system used to assess callers to NHS 111 and 999. We generated **500 medium-fidelity synthetic triage records** covering call handling, clinical assessment and the outcome of each call (its "disposition").

- built from [published NHS Pathways monthly triage data](https://digital.nhs.uk/services/nhs-pathways/nhs-pathways-service-information/monthly-triage-data), the dataset's technical specification and its disposition code mapping table, so no patient-level data was used
- every disposition code is valid (141 of the 247 available codes appear), and the split between 111 and 999 calls matches the published figures (75.6% and 24.4%)
- the median call duration is within about 5% of the published figure
- checks confirm that each record is internally consistent: timestamps in the right order, the clinician stage starting after the call handler stage, and outcomes that need a clinician always involving one

Pathways taught us different lessons from maternity data. Published totals often have to be broken down into their parts before they can be matched (call duration, for example, has to be split into its separate stages), and some details can't be made realistic without fuller code mapping tables. The symptom group codes, for example, are placeholders. The dataset is suited to testing pipelines and tools, not to analysing symptom patterns. Our [Pathways learnings](https://github.com/nhsengland/synthetic_data_skills/blob/main/.claude/skills/synthetic-data-generation/references/pathways.md) are part of the toolkit.

### Sharing the data

We aim to publish both synthetic datasets on the [NHS England Hugging Face page](https://huggingface.co/nhsengland) soon, so that anyone can use them to build and test their work.

The approach is now being taken forward to create synthetic test data for the Single Patient Record programme, and we're turning our guidance into a [synthetic data playbook](../playbooks/synthetic-data-playbook.md).

| Output | Link |
| ---- | ---- |
| Open Source Code & Documentation | [Synthetic Data Skills (GitHub)](https://github.com/nhsengland/synthetic_data_skills) |
| Synthetic MSDS generator | [GitHub](https://github.com/nhsengland/synthetic_data_skills/tree/main/generators/msds_medfi) |
| Technical report (MSDS) | [Synthetic MSDS v2.0 report](https://github.com/nhsengland/synthetic_data_skills/blob/main/generators/msds_medfi/REPORT.md) |
| Pathways learnings | [Synthetic Data Skills (GitHub)](https://github.com/nhsengland/synthetic_data_skills/blob/main/.claude/skills/synthetic-data-generation/references/pathways.md) |
| Synthetic MSDS and Pathways datasets | Coming soon to the [NHS England Hugging Face page](https://huggingface.co/nhsengland) |
| Synthetic data playbook | [Coming soon](../playbooks/synthetic-data-playbook.md) |
| Case Study | N/A |
| Algorithmic Impact Assessment | N/A |

[comment]: <> (The below header stops the title from being rendered (as mkdocs adds it to the page from the "title" attribute) - this way we can add it in the main.html, along with the summary.)
#
