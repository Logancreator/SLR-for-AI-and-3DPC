# AI-Driven 3D Point Cloud Analysis in Plant Phenotyping

**A Systematic Literature Review**

This repository accompanies the published article:

> Jianye Chang, Jason John Walsh, Eleni Mangina, Jue Ruan, and Sónia Negrão. **AI-driven 3D point cloud analysis in plant phenotyping: A systematic review.** *Smart Agricultural Technology*, 13 (2026), 101869.

**DOI:** <https://doi.org/10.1016/j.atech.2026.101869>

[![Article](https://img.shields.io/badge/Published-Smart_Agricultural_Technology-blue)](https://doi.org/10.1016/j.atech.2026.101869)
[![License](https://img.shields.io/badge/License-CC_BY_4.0-green.svg)](http://creativecommons.org/licenses/by/4.0/)

## About the Review

Three-dimensional point cloud (3DPC) data describe plant geometry and structure beyond what conventional 2D imaging provides. This systematic literature review (SLR) examines how artificial intelligence (AI) and machine learning (ML) methods are applied to 3DPC-based plant phenotyping.

Following PRISMA principles, the study developed a reproducible search strategy across eight databases:

- PubMed
- Web of Science
- IEEE Xplore
- ScienceDirect
- Scopus
- SpringerLink
- ACM Digital Library
- Wiley Online Library

The review considers plant phenotyping applications, 3D acquisition technologies, AI/ML algorithms, public datasets, evaluation metrics, study limitations, and future research directions.

## Key Findings

- Publications in this field increased rapidly after 2022.
- Deep learning, especially pointwise MLP-based networks, is widely used for point-cloud analysis.
- Transformer-based, graph-based, and hybrid models have shown a notable recent increase.
- Neural Radiance Fields (NeRF) and 3D Gaussian Splatting (3DGS) are emerging for 3D reconstruction and scene synthesis.
- Time-of-Flight (ToF) and Structure-from-Motion/Multi-View Stereo (SfM-MVS) remain major acquisition approaches.
- Most studies focus on trees/shrubs and cereals, with many studies considering a single species.
- Public-dataset adoption has increased since 2020, although overall usage remains limited.
- Major limitations include inconsistent data formats, limited model robustness and generalization, high computational cost, lab-to-field gaps, and reliance on species-specific models.

## Repository Contents

| Path | Description |
|---|---|
| [`AI-driven 3D point cloud analysis in plant phenotyping A Systematic Review.pdf`](./AI-driven%203D%20point%20cloud%20analysis%20in%20plant%20phenotyping%20A%20Systematic%20Review.pdf) | Published open-access article |
| [`literature/`](./literature/) | Collected PDF copies of articles in the literature corpus |
| [`doi/SLR Data Table.xlsx`](./doi/SLR%20Data%20Table.xlsx) | Main catalog of extracted study records and metadata |
| [`extra/`](./extra/) | Keyword and research-question supplementary spreadsheets |
| [`code/`](./code/) | R bibliometric-analysis scripts and Python GUI-automation demonstrations |
| [`code/README.md`](./code/README.md) | Detailed usage notes for the analysis and automation scripts |
| [`ignore/`](./ignore/) | Manuscript, response-to-reviewer, submission, and internal review files |

## Main Dataset

The workbook `doi/SLR Data Table.xlsx` contains 402 rows in the sheet **“SLR Papers - Jianye Chang”**. Its main fields include:

- title and item type
- author, institution, year, country, and DOI
- study purpose and key findings
- plant species and number of plants
- acquisition sensor and hardware/software
- algorithm and method
- public/private dataset status
- evaluation metrics and performance
- citation and reference information

Additional workbook sheets summarize sensor information, public datasets, and algorithms.

### Dataset Snapshot

The catalog contains records published from 2010 through 2024, with a strong increase in 2022–2024:

| Period | Papers |
|---|---:|
| 2010–2019 | 66 |
| 2020 | 27 |
| 2021 | 33 |
| 2022 | 55 |
| 2023 | 94 |
| 2024 | 127 |

| Item type | Count |
|---|---:|
| Journal article | 340 |
| Conference paper | 60 |
| Book section | 2 |

The public-dataset field is **1** for 65 records and **0** for 337 records.

> **Data-coverage note:** the published abstract reports a final analysis of 381 papers published from January 2017 through October 2025. The repository workbook is a 402-record catalog snapshot and is not identical to all records reported in every stage or section of the manuscript. Use the published article and the workbook together, and treat the workbook as the primary reproducible metadata snapshot.

## Literature Search and Screening

The search process used keyword groups for:

1. point-cloud terms;
2. plant and crop terms;
3. acquisition technologies;
4. phenotypic traits;
5. AI and ML methods.

The keyword combinations were submitted through OneSearch to generate 960 unique search strings, producing 7,680 valid database searches. Zotero/Zotlicate was used to detect duplicates, ASReview supported preliminary screening, and the remaining records were manually screened according to the inclusion and exclusion criteria described in the article.

The complete keyword list is available in [`extra/supplementary file 1 - keyword list.xlsx`](./extra/supplementary%20file%201%20-%20keyword%20list.xlsx).

## Reproducing the Analyses

The R scripts provide data loading, bibliometric analysis, and figure generation:

- `01_data_loading.R`: merge the study table with citation/item-type metadata.
- `02_item_type_analysis.R`: analyze publication types.
- `03_year_study_analysis.R`: analyze publication trends by year.
- `04_author_analysis.R`: analyze author-count distributions.
- `05_country_analysis.R`: analyze country distribution.
- `06_plant_analysis.R`: analyze plant and crop categories.
- `07_dl_ml_analysis.R`: analyze DL/ML trends.
- `08_sensor_analysis.R`: analyze sensor technologies.
- `09_algorithm_analysis.R`: classify and visualize algorithms.
- `10_public_data_analysis.R`: analyze public-dataset usage.
- `ultis.R`: shared plotting utilities.

### Requirements

- R 4.0 or newer
- R packages: `readxl`, `dplyr`, `tidyr`, `ggplot2`, `ggsci`, `viridis`, `gridExtra`, `writexl`

Install the required packages in R:

```r
install.packages(c(
  "readxl", "dplyr", "tidyr", "ggplot2",
  "ggsci", "viridis", "gridExtra", "writexl"
))
```

Several scripts were prepared for the original analysis environment and contain local paths. Before rerunning them, update paths such as `setwd("E:/git/phenomics/review")` and the workbook/CSV input names to match this repository.

The Python scripts in [`code/`](./code/) demonstrate GUI automation for mouse-coordinate logging and OneSearch interactions. They rely on historical screen coordinates and database interfaces, so they are reference implementations rather than stable, database-independent tooling.

## Citation

If you use this review or repository, please cite:

```bibtex
@article{Chang2026AI3DPC,
  title   = {AI-driven 3D point cloud analysis in plant phenotyping: A systematic review},
  author  = {Chang, Jianye and Walsh, Jason John and Mangina, Eleni and Ruan, Jue and Negr{\~a}o, S{\'o}nia},
  journal = {Smart Agricultural Technology},
  volume  = {13},
  year    = {2026},
  pages   = {101869},
  doi     = {10.1016/j.atech.2026.101869}
}
```

## Open Access and License

The article is published open access under the CC BY 4.0 license.

- Article: <https://doi.org/10.1016/j.atech.2026.101869>
- License: <http://creativecommons.org/licenses/by/4.0/>

The rights and licenses for individual PDFs in `literature/` remain subject to their respective publishers. They are provided for research and review purposes.
