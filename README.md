# Data Mining at GripGrab: Adding Cohesion to Product-Features with Data Normalization Artifacts for Sports Wears

DTU course 02807 Computational Tools for Data Science, Group 8:
Greta Gakaite, Francesco Fantin, Dumitrita Macarenco, Farhiya Mohamoud Adan Yusuf, Alejandro Garcia Bejarano

## Project

GripGrab is a Danish cycling brand that sells across Europe and Canada. Its product catalog uses 445 different feature names, and the same property often appears under different wording, such as "Light insulation", "Cool weather insulation" and "Insulating fleece inner". We group these feature names so that each group describes one product property, as a first step towards a shared feature vocabulary for the sales team.

All methods start from one similarity matrix between the 445 feature names. We compare agglomerative clustering (the company's earlier attempt, used as a baseline), DBSCAN, HDBSCAN and spectral clustering, the last one in three variants: general, filtered by product type, and two-level. The results are evaluated on the same matrix and checked against product data and hand-labelled pairs.


## Setup

Requirements: Python 3.11 or newer and about 2 GB of free disk space if you rebuild the similarity matrix.

```bash
git clone https://github.com/dumitritamacarenco/CTFDS-Project.git
cd CTFDS-Project
python -m venv .venv
```

Activate the environment:

- Windows: `.venv\Scripts\activate`
- macOS / Linux: `source .venv/bin/activate`

Then install the packages:

```bash
pip install -r requirements.txt
```

Open `final_report.ipynb` in Jupyter or VS Code, select the `.venv` kernel and run all cells. The full run takes about a minute.

By default the notebook reuses the saved similarity matrix (`REBUILD_MATRIX = False` in section 3), so no model is downloaded. To rebuild it, set `REBUILD_MATRIX = True`. The first time, this downloads the Qwen embedding model (about 1.2 GB) and takes a few minutes.

## Architecture

Everything is in `final_report.ipynb`, run top to bottom:

1. Preprocessing: cleans `data/catalog.json` into `features_en.json` and `products_en.json`
2. Data analysis
3. Similarity matrix: Qwen embeddings, TF-IDF and fuzzy matching, saved to `similarity.npz`
4. Agglomerative, DBSCAN, HDBSCAN
5. Spectral clustering: general, per product type, two-level
6. Evaluation

```
final_report.ipynb      code and results
requirements.txt
data/
  catalog.json          raw catalog (Salsify export)
  features_en.json      feature names and descriptions
  products_en.json      products, types and feature names
  similarity.npz        saved similarity matrix
  full_spectral_labels.csv
  eval_pairs.csv        hand-labelled pairs
```
