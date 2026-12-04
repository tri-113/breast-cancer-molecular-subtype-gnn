# Notebooks

## Main research notebook: GNN_Genes.ipynb

The main implementation is stored as [`GNN_Genes.ipynb.gz`](GNN_Genes.ipynb.gz), a gzip-compressed Jupyter notebook. Download it and decompress it to recover `GNN_Genes.ipynb`.

- **Windows:** use 7-Zip → Extract Here, or run: `python -c "import gzip,shutil; shutil.copyfileobj(gzip.open('GNN_Genes.ipynb.gz','rb'), open('GNN_Genes.ipynb','wb'))"`
- **macOS/Linux:** run `gzip -dk GNN_Genes.ipynb.gz`.

Open the extracted `.ipynb` in Jupyter Notebook or JupyterLab from the repository root.

The notebook contains the sequential research workflow: data checks, STRING mapping and graph construction, conventional ML baselines, GCN, Gene-Aware Residual GAT, differential-expression exploration, K-means, hybrid feature fusion and five-fold cross-fitted GAT probability stacking.

The notebook was cleaned for repository use: execution outputs and counters removed, local Windows paths changed to repository-relative paths, and model checkpoint save paths directed to `models/`. It has not yet been run end-to-end after these path changes.

Place source data files in `data/raw/` as described in [the data instructions](../data/README.md). Some installation cells uninstall/reinstall PyTorch for a specific CUDA build; do not run those cells unless intentionally configuring that environment.

The separately supplied `logistic regression.ipynb` contained zero cells and was not added. Logistic Regression, Random Forest and SVM baseline code is present in the main notebook.
