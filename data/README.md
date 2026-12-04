# Data directory

Raw TCGA-BRCA expression/annotation files and the STRING protein-links file are deliberately not included in this repository. The local working files used during this project were:

- `BRCA.exp.547.med.txt` — processed Agilent median-centred expression matrix.
- `BRCA.547.PAM50.SigClust.Subtypes.txt` — subtype annotation file.
- `9606.protein.links.v12.5.txt.gz` — STRING v12.5 human protein functional-association links.

Obtain files from the appropriate original resource, confirm their terms of use and record their versions/checksums before running the notebooks. Keep raw data in a local `data/raw/` folder, which is ignored by Git. Do not commit large raw datasets, restricted data, credentials or personal information.
