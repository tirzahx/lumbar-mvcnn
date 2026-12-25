# CLAIM 2024 checklist

Checklist for Artificial Intelligence in Medical Imaging (CLAIM): 2024 Update (Tejani et al., Radiol Artif Intell 2024;6(4):e240300, doi:10.1148/ryai.240300).
Status: Yes = reported; Partial = reported in part (see note); No = not done or not reported; NA = not applicable.
Section numbers refer to the manuscript.

| # | Item | Status | Where reported | Note |
|---|---|---|---|---|
| 1 | Identification as a study of AI methodology, specifying the category of technology | Yes | Title, Abstract | Multi-view deep learning (CNN) |
| 2 | Summary of study design, methods, results, and conclusions | Yes | Abstract | |
| 3 | Scientific and/or clinical background, including intended use and role of the AI approach | Yes | Introduction | |
| 4 | Study aims, objectives, and hypotheses | Partial | Introduction (last paragraphs) | Objectives stated; no formal hypothesis |
| 5 | Prospective or retrospective study | Yes | 2.1 | Retrospective, non-interventional |
| 6 | Study goal | Yes | Introduction, 2.1 | Development and internal evaluation of a multi-view ordinal grading model |
| 7 | Data sources | Yes | 2.2 | RSNA 2024 LumbarDISC (public, multi-institution) |
| 8 | Inclusion and exclusion criteria | Yes | 2.2, Table 2 | 1,975 released folders, 1,603 usable studies; 303 study-level pairs without all five grades and 5 with fewer than two views excluded |
| 9 | Data pre-processing | Yes | 2.3, 2.4 | Series selection, slice localization, intensity normalization, 300x300 inputs |
| 10 | Selection of data subsets | Yes | 2.3 | Orientation-based series selection; 3 slices per level |
| 11 | De-identification methods | NA | Declarations (Ethics) | Public, already de-identified dataset |
| 12 | How missing data were handled | Yes | 2.2, 2.3 | Missing grades excluded (no imputation); missing view replaced by a blank image |
| 13 | Image acquisition protocol | Partial | 2.1, 2.2 | Sequence types and availability reported; scanner and acquisition parameters not analysed (add to 4.4) |
| 14 | Definition of method(s) used to obtain the reference standard | Yes | 2.2 | Expert annotations as released by the dataset (three classes: Normal/Mild, Moderate, Severe) |
| 15 | Rationale for choosing the reference standard | Partial | 2.2 | Public expert-annotated benchmark; add one clause on why |
| 16 | Source of reference-standard annotations | Yes | 2.2 | Volunteer expert radiologists (ASNR, ASSR) [12] |
| 17 | Annotation of test set | Yes | 2.2 | All partitions are random subsets of one labeled release, so the same annotation process applies |
| 18 | Measures of inter- and intra-rater variability | No | 4.4 | Not available to us; cite the dataset paper if it reports them, otherwise list as a limitation |
| 19 | How data were assigned to partitions | Yes | 2.2, Table 2 | Random study-level split, seed 42, 70/15/15, no stratification |
| 20 | Level at which partitions are disjoint | Yes | 2.2 | Study level (all levels of a study in one partition) |
| 21 | Intended sample size | Yes | 2.10 | No prospective calculation; sample fixed by the public dataset; uncertainty by bootstrap |
| 22 | Detailed description of the model | Yes | 2.5, Table 4, Fig. 2 | Three view encoders, fusion, five ordinal heads |
| 23 | Software libraries, frameworks, and packages | Yes | 2.1, repository | PyTorch, timm, albumentations, pydicom, scikit-learn named; exact versions in requirements.txt |
| 24 | Initialization of model parameters | Yes | 2.5, 2.6 | ImageNet-pretrained backbones; fusion layers and heads trained from default initialization |
| 25 | Details of training approach | Yes | 2.6, 2.9, Tables 5 and 7 | Two-stage training, focal loss, sampler, Mixup, augmentation |
| 26 | Method of selecting the final model | Yes | 2.6, 2.8 | Best validation AUC checkpoint with early stopping; thresholds tuned on validation QWK |
| 27 | Ensembling techniques | Yes | 2.7 | Equal-weight probability averaging, 16-pass TTA |
| 28 | Metrics of model performance | Yes | 2.10 | AUC, strict and within-one accuracy, QWK, MCC, per-class sensitivity/specificity, ECE |
| 29 | Statistical measures of significance and uncertainty | Yes | 2.10, Table 9 | Study-level cluster bootstrap, 1,000 replicates, 95% percentile CIs |
| 30 | Robustness or sensitivity analysis | Yes | 2.10, 3.3, Table 12, Table 15 | Zero-shot view ablation; results by vertebral level |
| 31 | Methods for explainability or interpretability | Yes | 2.11, 3.5, Fig. 7 | Grad-CAM per view |
| 32 | Evaluation on internal data | Yes | 3.1 | Held-out test set, 241 studies |
| 33 | Testing on external data | No | 4.4 | No external validation; stated as a limitation |
| 34 | Clinical trial registration | NA | n/a | Retrospective study on public data |
| 35 | Numbers of patients or examinations included and excluded | Yes | 2.2, Table 2 | 1,603 studies; 7,707 of 8,015 study-level pairs eligible |
| 36 | Demographic and clinical characteristics of cases in each partition | Partial | 2.2, Table 3 | Class distributions per partition reported; age and sex not reported |
| 37 | Performance metrics and measures of statistical uncertainty | Yes | 3.1, 3.2, Tables 8-11 | |
| 38 | Estimates of diagnostic performance and their precision | Partial | 3.2, Tables 9-11 | CIs reported for AUC and accuracy; per-class sensitivity and specificity reported as point estimates |
| 39 | Failure analysis of incorrect results | Yes | 3.2, 4.3, Fig. 6, Fig. 10 | Confusion matrices, high-confidence errors |
| 40 | Study limitations | Yes | 4.4 | |
| 41 | Implications for practice, including intended use and/or clinical role | Yes | 4.4, Conclusion | Research use; no clinical claim, external validation required |
| 42 | Reference to the full study protocol or additional technical details | Yes | Supplementary materials, repository | |
| 43 | Statement about availability of software, trained model, and/or data | Yes | Declarations, repository | Code, split, thresholds and result tables in the repository; data from RSNA MIRA/Kaggle; trained weights not released |
| 44 | Sources of funding and other support; role of funders | Yes | Declarations (Funding) | No external funding |
