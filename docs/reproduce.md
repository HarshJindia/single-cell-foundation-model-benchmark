# Reproducing the benchmark

Run all analysis stages from the repository root. The original scripts are retained, including the initial strict feature-matching check. The successful retrieval used the shared-feature script.

## Input

Download the 10X H5AD asset for the public [Krasnow Lab Human Lung Cell Atlas](https://cellxgene.cziscience.com/collections/5d445965-6f1a-4b68-ba3a-b8f765155d3a), dataset ID `8c42cfd0-0b0a-46d5-910c-fc833d83c45e`. Save it as:

```text
data/Travaglini_Lung_Atlas_10x.h5ad
```

The analyzed asset has 65,662 observations and 24,769 features with raw integer UMI counts, Ensembl identifiers, donor IDs and normal disease status. The Census reference is separately pinned to release `2023-12-15`. The nine absent genes in that release are excluded from identity matching only. The benchmark raw data and model embeddings are never included in this repository.

## Environments

Use isolated environments for CPU analysis, GPU scVI and Census retrieval. The original analysis used Python 3.9 for the PCA and plotting stages and Python 3.10 for the GPU and Census stages. Install the appropriate CUDA-enabled PyTorch using the official PyTorch distribution before installing the GPU requirements. The verified scientific run used PyTorch 2.8.0 (CUDA 12.8), scVI 1.3.3, AnnData 0.11.4, scikit-learn 1.7.2 for GPU training, and CELLxGENE Census 1.18.0 for embedding retrieval. The environment files specify compatible packages; they are not an exhaustive historical lock.

```bash
python3.9 -m venv .venv-analysis
.venv-analysis/bin/python -m pip install -r requirements-analysis.txt

python3.10 -m venv .venv-scvi
# Install CUDA-enabled PyTorch 2.8.0 for your GPU platform.
.venv-scvi/bin/python -m pip install -r requirements-scvi.txt

python3.10 -m venv .venv-census
.venv-census/bin/python -m pip install -r requirements-census.txt
```

Training was performed on an NVIDIA A100 GPU. Use compute resources you are authorized to access; local data loading, PCA and hosted-embedding classification are CPU stages. The original major stages used eight CPU threads and requested 32 GB of RAM.

## Execution order

```bash
mkdir -p data results logs

.venv-analysis/bin/python scripts/01_prepare_and_pca.py
.venv-scvi/bin/python scripts/02_scVI_benchmark.py
.venv-census/bin/python scripts/03_census_embeddings_shared.py
.venv-census/bin/python scripts/04_foundation_benchmark.py
.venv-analysis/bin/python scripts/05_benchmark_figures.py
```

The first strict-matching script (`03_census_embeddings.py`) stopped when it encountered nine features absent in the historical Census release; it is retained for provenance, but is not part of the successful execution order. The shared-feature script requires unique matching across all benchmark observations. All hosted embeddings were finite. It may require network access and additional time to retrieve the data. This is a frozen-embedding evaluation, not a foundation-model pretraining or fine-tuning workflow.

## Results

The pipeline writes local intermediates under `data/` and outputs under `results/`. The committed `reports/` directory contains aggregate fold metrics, class-level evaluation summaries, the original figure PDF and a reformatted figure PDF based on identical scores. The user-provided per-class tables additionally contain classification-report summary rows.

The report distinguishes native embedding dimensions from training-only 50-dimensional reductions. The runtime column in the original output is preserved: PCA/scVI timings include fitting their local representations, while hosted-model timings cover downstream processing and classifier fitting, not retrieval or original model training.

The reformatted figures can be regenerated using `python scripts/07_replot_aggregates.py` with the report dependencies. The scientific report can then be rebuilt using `requirements-report.txt` and `python scripts/06_build_report.py` from the repository root. Both scripts use the small released tables and figures. DejaVu Serif fonts are required for the report; set `FOUNDATION_FONT_DIR` to the directory containing the two DejaVu Serif font files if they are not installed in the usual Linux location.

## Dashboard and tests

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python -m streamlit run app.py
```

CI checks syntax, aggregate result consistency and dashboard functionality using the small published tables. It requires no external scientific data, hosted embedding download or GPU.
