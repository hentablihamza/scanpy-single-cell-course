# Single-cell RNA-seq with Scanpy

A hands-on course on analysing single-cell RNA-seq data in Python. Six notebooks take you from an empty count matrix to annotated cell types, a differentiation trajectory and a differential expression result, using [Scanpy](https://scanpy.readthedocs.io) and two small public datasets that run comfortably on a laptop or a free Colab session.

The notebooks are written for people who know some Python and some biology but have not worked with single-cell data before. Each one explains the biological reason behind a step, shows the code, plots the result, and finishes with a short exercise.

![Annotated PBMC clusters](figures/annotated_umap.png)

## Notebooks

| # | Notebook | What it covers | Colab |
|---|---|---|---|
| 01 | [AnnData and loading](01_anndata_and_loading.ipynb) | Sparse count matrices, the slots of an `AnnData` object, first look at PBMC 3k | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/scanpy-single-cell-course/blob/main/01_anndata_and_loading.ipynb) |
| 02 | [Quality control and filtering](02_quality_control_and_filtering.ipynb) | Mitochondrial fraction, genes and UMIs per cell, choosing and applying cutoffs | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/scanpy-single-cell-course/blob/main/02_quality_control_and_filtering.ipynb) |
| 03 | [Normalization and HVGs](03_normalization_and_hvg.ipynb) | Library-size normalization, log transform, highly variable genes, scaling | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/scanpy-single-cell-course/blob/main/03_normalization_and_hvg.ipynb) |
| 04 | [PCA, UMAP and clustering](04_pca_umap_and_clustering.ipynb) | Principal components, neighbour graph, UMAP, Leiden at three resolutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/scanpy-single-cell-course/blob/main/04_pca_umap_and_clustering.ipynb) |
| 05 | [Marker genes and annotation](05_marker_genes_and_annotation.ipynb) | Wilcoxon marker ranking, canonical PBMC markers, labelling clusters, dot plots | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/scanpy-single-cell-course/blob/main/05_marker_genes_and_annotation.ipynb) |
| 06 | [Trajectories and downstream analysis](06_trajectories_and_downstream.ipynb) | PAGA and diffusion pseudotime on mouse haematopoiesis, volcano plot, saving `.h5ad` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/scanpy-single-cell-course/blob/main/06_trajectories_and_downstream.ipynb) |

Every notebook runs on its own from top to bottom. Notebooks 02 to 05 repeat the earlier preprocessing in a compact cell at the top, so you can open any of them directly.

## What you will build

Notebooks 01 to 05 follow one dataset, PBMC 3k from 10x Genomics (peripheral blood mononuclear cells from a healthy donor). Quality control keeps 2,638 of the 2,700 cells, Leiden clustering at resolution 1.0 finds 9 clusters, and marker genes group them into 8 blood cell types.

![Marker dot plot](figures/marker_dotplot.png)

Notebook 06 switches to the mouse myeloid progenitor data of Paul et al. (2015). PAGA recovers the branching between the erythroid and myeloid lineages, and diffusion pseudotime orders the cells along each branch.

![PAGA graph, lineages and pseudotime](figures/paga_trajectory.png)

## Running the notebooks

**In Colab:** click a badge above. The first cell installs Scanpy and the Leiden backend if they are missing; nothing else is needed. A CPU runtime is enough.

**Locally:**

```bash
git clone https://github.com/hentablihamza/scanpy-single-cell-course.git
cd scanpy-single-cell-course
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyterlab
jupyter lab
```

The notebooks were tested with Python 3.12 (Scanpy 1.12) and Python 3.13 (Scanpy 1.13). On a CPU, each one finished in under a minute.

### Data

Both datasets are small and are downloaded by Scanpy the first time a notebook needs them: PBMC 3k is about 6 MB and Paul15 about 10 MB. They are saved in a local `data/` folder, which is listed in `.gitignore` together with every `.h5ad` file, so no data ends up in the repository.

## Repository layout

```
scanpy-single-cell-course/
├── 01_anndata_and_loading.ipynb
├── 02_quality_control_and_filtering.ipynb
├── 03_normalization_and_hvg.ipynb
├── 04_pca_umap_and_clustering.ipynb
├── 05_marker_genes_and_annotation.ipynb
├── 06_trajectories_and_downstream.ipynb
├── figures/              plots saved by the notebooks
├── requirements.txt
└── LICENSE
```

## References

- Wolf, F. A., Angerer, P. & Theis, F. J. (2018). SCANPY: large-scale single-cell gene expression data analysis. *Genome Biology*, 19, 15. https://doi.org/10.1186/s13059-017-1382-0
- Luecken, M. D. & Theis, F. J. (2019). Current best practices in single-cell RNA-seq analysis: a tutorial. *Molecular Systems Biology*, 15, e8746. https://doi.org/10.15252/msb.20188746
- Traag, V. A., Waltman, L. & van Eck, N. J. (2019). From Louvain to Leiden: guaranteeing well-connected communities. *Scientific Reports*, 9, 5233. https://doi.org/10.1038/s41598-019-41695-z
- McInnes, L., Healy, J. & Melville, J. (2018). UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction. arXiv:1802.03426. https://arxiv.org/abs/1802.03426
- Wolf, F. A., Hamey, F. K., Plass, M. et al. (2019). PAGA: graph abstraction reconciles clustering with trajectory inference through a topology preserving map of single cells. *Genome Biology*, 20, 59. https://doi.org/10.1186/s13059-019-1663-x
- Haghverdi, L., Büttner, M., Wolf, F. A., Buettner, F. & Theis, F. J. (2016). Diffusion pseudotime robustly reconstructs lineage branching. *Nature Methods*, 13, 845–848. https://doi.org/10.1038/nmeth.3971
- Paul, F., Arkin, Y., Giladi, A. et al. (2015). Transcriptional heterogeneity and lineage commitment in myeloid progenitors. *Cell*, 163, 1663–1677. https://doi.org/10.1016/j.cell.2015.11.013

## License

MIT, see [LICENSE](LICENSE).
