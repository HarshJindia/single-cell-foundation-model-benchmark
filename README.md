# Single-cell foundation model benchmark

A donor-held-out comparison of classical dimensionality reduction, probabilistic representation learning and pretrained single-cell representations for cell-type annotation.

**Status:** Work in progress. The PCA and scVI baselines were completed on December 5, 2026.

## Dataset and evaluation

Public [Krasnow Lab Human Lung Cell Atlas, 10X](https://cellxgene.cziscience.com/collections/5d445965-6f1a-4b68-ba3a-b8f765155d3a) (Travaglini et al., 2020).

- Original dataset: 65,662 cells and 24,769 genes from three donors.
- Benchmark cohort: 62,160 cells across 28 author-annotated cell types, each represented by at least 20 cells per donor.
- Three leave-one-donor-out folds. Feature selection for the classical baselines uses training donors only.
- PCA and scVI both use 2,000 features and 50-dimensional representations. A standardized, class-weighted logistic regression classifier is fitted separately for each fold.

## Initial results — December 5, 2026

| Method | Mean accuracy | Balanced accuracy | Macro F1 | Weighted F1 |
| --- | ---: | ---: | ---: | ---: |
| PCA | 88.24% | 86.18% | 82.99% | 88.30% |
| scVI | 86.86% | 84.97% | 81.62% | 86.87% |

Means are unweighted across the three held-out donors.

| Held-out donor | Test cells | PCA accuracy | scVI accuracy |
| --- | ---: | ---: | ---: |
| 1 | 9,554 | 88.25% | 88.71% |
| 2 | 27,738 | 87.38% | 83.23% |
| 3 | 24,868 | 89.08% | 88.63% |

PCA performed slightly better across donors under the configurations tested. The scVI benchmark used 50 training epochs per fold with an NVIDIA A100 GPU; its encoder was trained exclusively on the two training donors in each fold. This result is specific to the selected cohort, representations and classifier, not a general ranking of the methods.

## Next steps

- Validate alignment to the CELLxGENE Census release before comparing publicly hosted scGPT, Geneformer and UCE embeddings.
- Evaluate representation quality on the same cohort and donor splits.
- Release analysis scripts, aggregate results and a reproducibility guide after validation.

The benchmark evaluates descriptive cell-type annotation, not clinical prediction. Donor-held-out evaluation of a downstream classifier does not establish that a donor was absent from a foundation model's original training corpus.
