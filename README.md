# Single-cell foundation model benchmark

![CI](https://github.com/HarshJindia/single-cell-foundation-model-benchmark/actions/workflows/ci.yml/badge.svg)

A donor-held-out benchmark of classical and pretrained representations for descriptive cell-type annotation on a public healthy human lung atlas. Five methods were compared in eight configurations using the same 62,160 cells and three donor splits.

## Project overview

- [Scientific report](reports/foundation_model_report.pdf)
- [Benchmark figures](reports/benchmark_figures.pdf)
- [Fold-level results](reports/fold_metrics.csv)
- [Reproduction guide](docs/reproduce.md)

### Dataset

The [Krasnow Lab Human Lung Cell Atlas, 10X](https://cellxgene.cziscience.com/collections/5d445965-6f1a-4b68-ba3a-b8f765155d3a) contains 65,662 cells, 24,769 genes and three donors. The benchmark retained 62,160 cells representing 28 author-annotated cell types shared across donors (at least 20 cells per donor per type).

Three leave-one-donor-out folds use two donors to fit the downstream classifier and the remaining donor for evaluation. Both local representations use 2,000 genes selected from training donors only and 50 latent dimensions. Hosted scGPT, fine-tuned Geneformer and UCE embeddings from CELLxGENE Census release `2023-12-15` were matched uniquely across the 24,760 shared genes and donor identifiers. All 62,160 cells had finite embeddings for all three methods.

## Results

Unweighted mean over the three held-out donors.

| Model | Dimensions | Accuracy | Balanced accuracy | Macro F1 | Weighted F1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| scGPT | 50 | **88.68%** | **86.25%** | **83.36%** | **88.71%** |
| PCA | 50 | 88.24% | 86.18% | 82.99% | 88.30% |
| UCE | 1,280 | 88.18% | 84.14% | 82.71% | 88.01% |
| scGPT | 512 | 88.16% | 84.80% | 82.88% | 88.02% |
| Geneformer | 512 | 87.01% | 84.93% | 82.55% | 87.01% |
| scVI | 50 | 86.86% | 84.97% | 81.62% | 86.87% |
| UCE | 50 | 86.49% | 85.77% | 82.47% | 87.04% |
| Geneformer | 50 | 84.83% | 84.50% | 80.45% | 85.09% |

The reduced scGPT representation achieved the highest mean accuracy, balanced accuracy and macro F1. PCA was close: the difference in mean accuracy was 0.45 percentage points. Reducing scGPT from 512 to 50 dimensions lowered downstream classification runtime from 164.64 to 12.63 seconds per fold, approximately 13-fold. Dimensionality reduction is fitted only on the training donors.

These are descriptive comparisons, not proof that any method is generally superior. The three hosted embedding models were not trained or executed from checkpoints in this project. Their published representations are evaluated using a standardized class-weighted logistic regression classifier.

## Interactive dashboard

The dashboard uses the released aggregate metrics and does not require the original expression matrix, model weights, or GPU.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Explore overall metrics, donor-level variability and runtime tradeoffs for the hosted representations. Download the scientific report directly in the app.

## Reproducibility

The [analysis scripts](scripts/) contain the completed workflow. PCA, scVI and Census retrieval use separate environments; see the [reproduction guide](docs/reproduce.md).

```bash
python -m unittest discover -s tests -v
```

Automated checks verify the aggregate dataset, split consistency, metrics, script syntax, and dashboard views. They do not retrain the scientific models.

## Limitations

- This is one public study with three normal-status donors and a closed set of shared cell labels. Rare types absent from any donor were excluded. This is not a clinical assessment.
- Holding out a donor for downstream classification does not establish independence from the hosted model's original pretraining or fine-tuning corpus. The Census Geneformer representation is described as fine-tuned, not Geneformer V2.
- Nine genes were unavailable in the historical Census release. Matching used 24,760 shared genes, not a full-transcriptome identity check.
- PCA and scVI learn representations locally. Hosted-model timings omit pretraining and retrieval costs, so they must not be interpreted as end-to-end comparisons.

## References

- Travaglini et al. (2020). A molecular cell atlas of the human lung from single-cell RNA sequencing. [Nature](https://doi.org/10.1038/s41586-020-2922-4).
- Lopez et al. (2018). Deep generative modeling for single-cell transcriptomics. [Nature Methods](https://doi.org/10.1038/s41592-018-0229-2).
- CELLxGENE Census. [Hosted embedding benchmark and provenance](https://chanzuckerberg.github.io/cellxgene-census/articles/2024/20240710_embedding_metrics_dec_2023_lts.html).
