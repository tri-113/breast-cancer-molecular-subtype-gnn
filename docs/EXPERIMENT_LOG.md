# Experiment Log — progress through 4 December 2026

## Scope and status

This log records the experiment history at the point where active modelling was paused to prepare a repository. It is a transparent record, not a claim that the pipeline is final or independently validated.

## Dataset and split

- Historical TCGA-BRCA 2012 expression cohort.
- Expression file: `BRCA.exp.547.med.txt`; annotation file: `BRCA.547.PAM50.SigClust.Subtypes.txt`.
- Processed Agilent median-centred microarray expression values.
- Initial matched matrix: 547 samples × 17,814 features.
- Tissue filtering: 522 tumour, 22 tumour-adjacent normal, 3 metastatic. The four-class tumour task excludes the 22 adjacent-normal samples, 3 metastatic samples and 8 tumour samples labelled Normal-like.
- Four-class cohort: 514 samples; LumA 231, LumB 127, Basal 98, Her2 58.
- Outer stratified split: 411 training / 103 test, random state 42.
- Inner split of outer training: 328 training / 83 validation.
- Label encoding order: Basal = 0, Her2 = 1, LumA = 2, LumB = 3.

## Graph construction

- STRING v12.5 human protein functional-association resource.
- Initial mapping: 17,077 of 17,814 input gene symbols mapped (95.86%); 16,949 unique STRING IDs.
- A nomenclature-consistency/one-to-one filtering step retained 16,849 mappings. This is a mapping consistency filter, not independent experimental validation of every mapping.
- 48 of 50 matched PAM50 signature genes were excluded from the primary predictor feature set to reduce direct circularity.
- Primary model matrix: 514 × 16,801, with feature order aligned to the primary induced graph.
- Broad graph analysis used STRING combined_score ≥400: 16,949 nodes and 954,554 undirected edges.
- GAT configuration used a stricter combined_score ≥700 threshold: 475,964 directed edges, edge attributes retained as confidence values. Self-loops were enabled in GAT layers.
- STRING associations do not necessarily represent direct physical interactions or causal relationships.

## Conventional machine-learning baselines

Initial baseline results on the 103-patient held-out test split:

| Model | Accuracy | Macro F1 | Note |
|---|---:|---:|---|
| Logistic Regression | 0.8641 | 0.8657 | Preliminary; preprocessing comparability should be reviewed |
| Random Forest (200 trees) | 0.8350 | 0.8169 | Preliminary baseline |
| RBF-SVM (C=1) | 0.8544 | 0.8661 | Scale-sensitive; standardisation consistency should be reviewed |

These baseline metrics are not yet a fully controlled comparison. They should be rerun in leakage-controlled pipelines before making a definitive ranking.

## GCN

- Two-layer GCN, hidden dimension 32, mean pooling, classifier to four classes.
- Weighted and unweighted experiments both showed prediction collapse toward LumA.
- Best recorded validation macro F1: 0.1542; validation accuracy approximately 0.4458.
- Layer-wise representation variation decreased; this is consistent with possible over-smoothing but does not prove over-smoothing.
- Retained as a negative/diagnostic result.

## Gene-Aware Residual GAT

Architecture summary:

- Learned gene identity embedding (8 dimensions).
- Linear projection of each patient-specific expression value to 8 dimensions.
- Addition of identity and expression representations.
- Two GATv2Conv layers, one attention head, edge_dim=1, residual connections, dropout 0.2.
- Learned attention pooling to an 8-dimensional patient embedding.
- Four-class linear classifier.
- Adam, learning rate 0.001, weight decay 0.0005; class-weighted cross-entropy.
- STRING combined scores were passed as edge attributes to attention; they were not used as direct multiplicative weights on expression values.

### Corrected preprocessing variants

Validation on the 83-patient inner validation set:

| Variant | Preprocessing | Best epoch | Accuracy | Macro F1 |
|---|---|---:|---:|---:|
| Original-scale GAT | Median imputation fitted on inner 328; original expression scale retained | 18 | 0.6988 | 0.6376 |
| Standardised GAT | Same train-only imputation; StandardScaler fitted on inner 328 | 23 | 0.6988 | 0.5485 |

An earlier standardised run with imputation fitted on all 411 outer-training observations including validation was excluded from model selection because preprocessing had seen validation observations.

### Initial outer held-out test evaluation

The final original-scale GAT trained on all 411 outer-training patients for 18 epochs was evaluated once on the 103-patient test split:

- Accuracy: 0.7184
- Macro F1: 0.5454
- Basal recall: 1.00 (20/20)
- Her2 recall: 0.00 (0/12)
- LumA recall: 0.98 (45/46)
- LumB recall: 0.36 (9/25)

The test split has been inspected; do not use it repeatedly for hyperparameter tuning.

## Differential-expression exploration

Mann–Whitney U tests were run on the 328 inner-training patients for HER2 vs all other classes and LumB vs LumA, with rank-biserial effect sizes and Benjamini–Hochberg adjustment.

- HER2 vs rest: 3,625 features with adjusted p < 0.05.
- LumB vs LumA: 5,583 features with adjusted p < 0.05.

The outputs currently use STRING protein IDs; map them back to verified gene symbols before biological interpretation. Statistical significance alone does not establish useful predictive value or causality.

## K-means clustering

- Fitted on inner-training patients only.
- Selected 500 most variable features using inner training only.
- StandardScaler fitted on inner training; KMeans with 4 clusters, k-means++, n_init=20, max_iter=500, random_state=42.

Training cluster counts: 89, 60, 115, 64.

Training cluster/subtype pattern:

| Cluster | Basal | Her2 | LumA | LumB |
|---|---:|---:|---:|---:|
| 0 | 1 | 2 | 77 | 9 |
| 1 | 60 | 0 | 0 | 0 |
| 2 | 0 | 1 | 64 | 50 |
| 3 | 1 | 34 | 7 | 22 |

Training clustering metrics: ARI 0.3946; NMI 0.5190; silhouette 0.0756.

Validation cluster counts: 19, 16, 33, 15.

Validation cluster/subtype pattern:

| Cluster | Basal | Her2 | LumA | LumB |
|---|---:|---:|---:|---:|
| 0 | 0 | 0 | 18 | 1 |
| 1 | 16 | 0 | 0 | 0 |
| 2 | 0 | 0 | 18 | 15 |
| 3 | 0 | 9 | 1 | 5 |

Validation clustering metrics: ARI 0.4253; NMI 0.6090; silhouette 0.0724.

Interpretation: clustering membership showed reproducible relationships with subtype labels, especially for Basal and HER2. Low silhouette values indicate weak geometric separation; clusters are not perfect subtype partitions.

## Initial GAT-representation + K-means feature-fusion experiment

A corrected original-scale GAT generated an 8-dimensional patient representation; K-means supplied four centroid distances. StandardScaler + balanced Logistic Regression was evaluated on the 83 validation patients.

| Features | Dimensions | Accuracy | Macro F1 |
|---|---:|---:|---:|
| GAT representation only | 8 | 0.7711 | 0.7799 |
| K-means distances only | 4 | 0.8072 | 0.8343 |
| GAT representation + K-means distances | 12 | 0.8434 | 0.8563 |

The 0.8563 result is exploratory: the GAT embeddings for the training patients were generated by a GAT trained on those same patients, creating in-sample representation bias. It should not be presented as a definitive estimate of hybrid generalisation.

## Five-fold cross-fitted GAT probability experiment (4 December 2026)

A StratifiedKFold procedure with five folds was run on the 328 inner-training patients. Fold sizes were 66, 66, 66, 65 and 65 held-out patients. Each fold trained a fresh GAT on the other 262 or 263 patients for 18 epochs; fold-specific median imputation was fitted on that fold's training partition and applied to its held-out fold. Every inner-training patient received four out-of-fold class probabilities.

- OOF probability matrix: 328 × 4; no missing predictions.
- A separate full-training GAT was then fitted on all 328 inner-training patients (imputer fitted on those 328) and generated validation probabilities for 83 patients.
- Class order: Basal, Her2, LumA, LumB.

Important optimisation difference: the cross-fitting code used weighted cross-entropy with `reduction="sum"` for single-patient updates so class weights did not cancel. This changes the optimisation objective relative to a weighted mean reduction in the earlier implementation. Therefore, the following direct GAT result is not a controlled comparison isolating cross-fitting alone.

### Direct GAT results from this run

| Evaluation | Accuracy | Macro F1 |
|---|---:|---:|
| Direct out-of-fold predictions on 328 inner-training patients | 0.6067 | 0.5688 |
| Full-training GAT on 83 validation patients | 0.5783 | 0.4636 |

Validation class recall: Basal 0.6875; Her2 0.0000; LumA 0.8378; LumB 0.2857.

Fold macro F1 values: fold 1 = 0.5795; fold 2 = 0.4277; fold 3 = 0.6733; fold 4 = 0.5189; fold 5 = 0.5627. Variation suggests sensitivity to training subset/initialisation/order.

### Logistic Regression stacking results

Training features were the 328 OOF GAT probabilities and the existing K-means centroid distances; validation features were full-training GAT probabilities and validation K-means distances.

| Meta-classifier inputs | Accuracy | Macro F1 |
|---|---:|---:|
| GAT probabilities only | 0.6145 | 0.5211 |
| K-means distances only | 0.8072 | 0.8343 |
| GAT probabilities + K-means distances | 0.7831 | 0.7960 |

The cross-fitted stacking model did not outperform K-means distances alone. Class recall for the hybrid was Basal 1.00, Her2 0.667, LumA 0.730, LumB 0.762; K-means-only recall was Basal 1.00, Her2 1.00, LumA 0.649, LumB 0.857.

### Remaining limitation of cross-fitting

The GAT probability features for training patients are out-of-fold. However, the K-means model and scaler were fitted once on all 328 inner-training patients, and centroid distances for those same patients are in-sample with respect to K-means fitting. Thus the complete hybrid pipeline is not yet fully cross-fitted/nested. A fully cross-fitted K-means feature branch would require fitting the selector, scaler and K-means model within each training fold and transforming that fold's held-out patients.

## Current interpretation as of 4 December 2026

- The current strongest exploratory validation score is 0.8563 macro F1 from the initial GAT-embedding + K-means-distance fusion, but it has in-sample GAT representation bias.
- K-means centroid distances with Logistic Regression achieved 0.8343 macro F1 in validation and currently provide the strongest of the more conservative stacking comparisons reported here; the training-distance feature generation is still not cross-fitted.
- The later direct GAT run had weak validation performance (macro F1 0.4636), particularly for HER2 and LumB, but its loss reduction/training details differ from the earlier corrected GAT run.
- No controlled experiment has yet isolated the contribution of the biological STRING topology. GAT-with-real-graph vs GAT-without-edges/randomised-edges remains a key planned ablation.
- Model explanations, Reactome pathway attribution and METABRIC external validation have not yet been completed.

## Pause point and next priorities

Active modelling is paused for repository preparation. When work resumes:

1. Archive the exact notebooks/scripts, configurations, package environment, split indices, mapping tables, feature list, graph edge list and checkpoints.
2. Conduct controlled graph ablations using identical folds and training procedures.
3. Run consistent nested/cross-fitted evaluation for tabular and graph methods; keep feature selection, imputation and scaling inside training folds.
4. Select a model based on macro F1, per-class recall and variability, not accuracy alone.
5. Proceed to feature attribution and pathway analysis only after the predictive pipeline is stable.
6. Attempt independent external validation only after feature and label compatibility review.
