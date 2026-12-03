# Data Mining at GripGrab

Adding Cohesion to Product-Features with Data Normalization Artifacts for Sports Wears

DTU course 02807 Computational Tools for Data Science, Group 8: Greta Gakaite, Francesco Fantin, Dumitrita Macarenco, Farhiya Mohamoud Adan Yusuf, Alejandro Garcia Bejarano.

## Project

GripGrab is a Danish cycling brand that sells across Europe and Canada. Its product catalog uses 445 different feature names, and the same property often appears under different wording, such as "Light insulation", "Cool weather insulation" and "Insulating fleece inner". We group these feature names so that each group describes one product property, as a first step towards a shared feature vocabulary for the sales team.

All methods start from one similarity matrix between the 445 feature names. We compare agglomerative clustering (the company's earlier attempt, used as a baseline), DBSCAN, HDBSCAN and spectral clustering, the last one in three variants: general, filtered by product type, and two-level. All results are evaluated on the same matrix and checked against the product data.

## Setup

You need Python 3.11 or newer.

```
git clone https://github.com/dumitritamacarenco/CTFDS-Project.git
cd CTFDS-Project
python -m venv .venv
```

Activate the environment with `.venv\Scripts\activate` on Windows or `source .venv/bin/activate` on macOS and Linux, then install the packages:

```
pip install -r requirements.txt
```

## Running the notebook

Open `final_report.ipynb` in Jupyter or VS Code, select the `.venv` kernel and run all cells. The full run takes about a minute.

By default the notebook reuses the saved similarity matrix (`REBUILD_MATRIX = False` in section 3), so no model is downloaded. To rebuild it, set `REBUILD_MATRIX = True`. The first time, this downloads the Qwen embedding model (about 1.2 GB) and takes a few minutes.

## Contents

The notebook runs from top to bottom:

1. Data overview and preprocessing: turns `data/catalog.json` into `features_en.json` and `products_en.json`
2. Data analysis
3. Similarity matrix: Qwen embeddings, TF-IDF and fuzzy matching, saved to `similarity.npz`
4. General clustering: agglomerative, DBSCAN, HDBSCAN
5. Graph clustering: spectral clustering on all feature names, per product type, and in two levels
6. Evaluation of all methods
7. Limitations and future work

Files in `data/`:

- `catalog.json`: raw product catalog (Salsify export)
- `features_en.json`: feature names and their descriptions
- `products_en.json`: products with their type and feature names
- `similarity.npz`: saved similarity matrix
