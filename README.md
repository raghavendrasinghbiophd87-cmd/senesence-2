# 🧬 Cancer Senescence Pathway Screening & Single-Cell Landscape Analysis

A deterministic, end-to-end bioinformatics and statistical validation pipeline for mapping canonical human cancer senescence regulators, projecting single-cell transcriptomic states, and generating publication-ready figures and LaTeX tables.

---

## 📋 Overview

This repository contains a self-contained Jupyter Notebook workflow designed to analyze cellular senescence and the Senescence-Associated Secretory Phenotype (SASP) across **30,000 simulated single cells**. 

The pipeline categorizes cells into three progressive biological states:
1. **Proliferating Tumor** (Basal baseline)
2. **Oncogene-Induced Senescence (OIS)** (Cell cycle arrest driven by `CDKN2A`, `CDKN1A`, `TP53`, `RB1`)
3. **SASP Secretory Arrest** (Hyper-secretory core driven by `IL6`, `CXCL8`, `NFKB1`, `MTOR`, `AKT1`)

### Key Features
* **Automated Database Cross-Referencing:** Queries **NCBI Entrez GenBank** and **MyGene.info** (KEGG & Reactome pathways) with built-in offline fallback matrices to guarantee uninterrupted execution behind firewalls.
* **Dimensionality Reduction & Topological Mapping:** Extracts principal pathway components (PCA/UMAP coordinate projections), computes cluster centroids, and measures pairwise Euclidean separation vectors.
* **Rigorous Statistical Validation:** Computes Global & Cohort Silhouette Scores, Davies-Bouldin Indices, One-Way ANOVA (F-statistics), and pairwise Tukey's HSD post-hoc contrasts.
* **Manuscript-Ready Exports:** Automatically saves high-resolution (450 DPI) journal-style plots, CSV data tables, and copy-pasteable **Markdown** and **LaTeX (`booktabs`)** tables.

---

## 🛠️ Tech Stack & Dependencies

* **Python 3.8+**
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning & Statistics:** `scikit-learn`, `scipy`, `statsmodels`
* **Visualization:** `matplotlib`, `seaborn`
* **APIs:** `urllib` (Standard library HTTP client for NCBI E-utilities & MyGene.info)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd senesence-2
   ```

2. **Install required packages:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels jupyter
   ```

---

## 🚀 Usage

1. **Configure API Settings (Optional):**
   In the first code cell, update `NCBI_EMAIL` with your academic email address to comply with NCBI E-utilities rate limits:
   ```python
   CONFIG = {
       'NCBI_EMAIL': 'your_academic_email@domain.com',
       'SEARCH_TERM': '(cellular senescence[Title/Abstract] OR cancer senescence[Title/Abstract]) AND "Homo sapiens"[Organism]'
   }
   ```

2. **Run the Notebook:**
   Launch Jupyter Notebook or JupyterLab and run all cells sequentially:
   ```bash
   jupyter notebook
   ```

---

## 📊 Generated Outputs

Running the pipeline produces a complete suite of CSV datasets, manuscript tables, and 450 DPI figures in your working directory:

### 1. Gene & Pathway Cross-Reference Tables

| File Name | Description |
| :--- | :--- |
| `cancer_senescence_gene_pathways.csv` | NCBI Gene IDs, chromosome locations, and functional summaries for 10 core regulators. |
| `cancer_senescence_pathway_mappings.csv` | Cross-referenced KEGG (`hsa`) and Reactome (`R-HSA`) signaling identifiers. |
| `cancer_senescence_kegg_mappings.csv` | Flattened KEGG pathway annotations for oncology and aging networks. |

### 2. Spatial & Statistical Validation Reports

| File Name | Description |
| :--- | :--- |
| `cancer_senescence_umap_coordinates.csv` | 2D embedding coordinates (`UMAP_1`, `UMAP_2`) and expression values for all 30,000 cells. |
| `cancer_senescence_centroids_report.csv` | Geometric centroids and pairwise Euclidean distances between biological states. |
| `cancer_senescence_validation_report.csv` | Global Silhouette Score (`0.8846`), Davies-Bouldin Index (`0.1998`), and cohort isolation metrics. |
| `cancer_senescence_transition_rates.csv` | Quantified stable core vs. transitional cell counts ($s_i < 0$) across cohorts. |
| `cancer_senescence_descriptive_stats.csv` | Sample count, mean, median, and variance for primary senescence markers. |
| `cancer_senescence_anova_results.csv` | One-Way ANOVA degrees of freedom, $F$-statistics, and $p$-values. |
| `cancer_senescence_tukey_results.csv` | Pairwise Tukey's HSD mean differences, 95% confidence intervals, and adjusted $p$-values. |

### 3. Manuscript-Ready Text Exports (Markdown & LaTeX)
* `manuscript_tables_output.txt` — Pathway transition rate tables.
* `manuscript_stats_tables.txt` — Descriptive expression statistics.
* `manuscript_anova_tables.txt` — One-Way ANOVA validation metrics.
* `manuscript_tukey_tables.txt` — Tukey's HSD post-hoc contrast matrix.

### 4. Publication Figures (450 DPI)
* `cancer_senescence_umap_plot.png` — Categorical UMAP projection across 30k cells.
* `cancer_senescence_colored_umap.png` — 2D density gradient UMAP highlighting cohort cores.
* `cancer_senescence_distance_map.png` — Annotated cluster topology with centroid separation vectors.
* `cancer_senescence_silhouette_width_plot.png` — Silhouette coefficient distribution across cell cohorts.
* `cancer_senescence_heatmap.png` — Row Z-score expression heatmap grouped by functional module.
* `cancer_senescence_violin_plots.png` — Multi-panel violin & boxplot expression distributions.
* `cancer_senescence_forest_plot.png` — Pairwise Tukey's HSD 95% confidence interval forest plot.
* `cancer_senescence_bubble_matrix.png` — Dot/bubble matrix showing expression intensity and percent expressing cells.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Feel free to open a pull request or submit an issue to suggest additional pathway markers or statistical modules.

---

**Author:** Raghavendra Singh ([@raghavendra-singh](https://github.com))
