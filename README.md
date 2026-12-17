# Norman et al. 2019 Perturb-seq analysis

Final project (BIOE C249): analysis of the CRISPRa Perturb-seq screen in K562 cells from Norman et al. 2019, *Science* (GEO GSE133344).

## Data

The data files are **not** included in this repository (they are large and git-ignored). Before running the notebook, download these files from GEO accession [GSE133344](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE133344) ("Supplementary file" section at the bottom of the page) and place them in the project root (same folder as the notebook):

- `GSE133344_filtered_matrix.mtx.gz` (~1.1 GB) — 33,694 genes x 111,668 cells
- `GSE133344_filtered_genes.gz`
- `GSE133344_filtered_barcodes.gz`
- `GSE133344_raw_cell_identities.gz` — guide identity of each cell

GEO also ships `GSE133344_raw_matrix.mtx.gz`. **Do not use it**: its columns are the 5,898,240 droplet barcodes, almost all of them empty droplets, not the 111,668 barcodes that Cell Ranger called as cells. The notebook's QC thresholds and all the results below assume the **filtered** matrix.

The guide identities are taken from the **raw** identity table on purpose: it is a superset of `GSE133344_filtered_cell_identities.gz` and covers 100% of the filtered matrix's barcodes (the two tables disagree on the guide call for 10 cells out of 111,445). Ambiguous cells are removed by the notebook's own guide filter in section 2.

The first time you run section 1 of the notebook, it builds a `norman2019_filtered.h5ad` cache (~3 GB) next to these files so later runs load in seconds; this cache is also git-ignored. If you ever switch input files, delete the cache first — otherwise the notebook silently reloads the old one.

Figures and tables produced by the notebook are written to `results/`.

## Setup

Install the packages with `pip install -r requirements.txt`, then `pip install --no-deps scprep` (scprep pins an old pandas).
Open `norman2019_analysis.ipynb`, run section 0, then work through the sections in order.
