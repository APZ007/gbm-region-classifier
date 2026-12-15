# Glioblastoma anatomic region from gene expression (Ivy GAP)

## Question

Can RNA-seq predict a sample's H\&E-defined anatomic region, and how does JAK-STAT target gene expression vary between regions?

## Data

Ivy Glioblastoma Atlas Project, anatomic structures RNA-seq (GEO GSE107559; Puchalski et al., Science 2018).
Gene sets: MSigDB Hallmark, retrieved with gseapy.

## Methods

log2(FPKM+1); leave-one-tumour-out validation; gene selection inside each training fold; logistic regression and random forest against a baseline; mean z-score pathway scores.

Mesenchymal signature check: JAK-STAT score vs a mesenchymal gene signature, as a Spearman partial correlation controlling for macrophage markers (AIF1, CD68, ITGAM), with a bootstrap confidence interval over tumours. Signature source: *state here, e.g. Wang et al. 2017 (Cancer Cell 32:42-56), Table S1, mesenchymal genes*. Genes shared with the JAK-STAT set or the macrophage controls were removed.

## Results

*### 1. Predicting anatomic region from expression*

*122 microdissected samples from 10 tumours (Ivy GAP) were classified into five*

*regions: leading edge (LE), infiltrating tumour (IT), cellular tumour (CT),*

*pseudopalisading cells around necrosis (CTpan) and microvascular proliferation*

*(CTmvp). Each tumour was held out in turn (leave-one-tumour-out), so the model*

*was always tested on a tumour it had not seen. Gene selection and scaling were*

*done inside each training fold.*



*| Model | Accuracy | Balanced accuracy |*

*|---|---|---|*

*| Baseline (always predicts CT) | 0.246 | 0.200 |*

*| Logistic regression | 0.893 | 0.886 |*

*| Random forest | 0.869 | 0.861 |*



*Logistic regression was chosen as the main model before the results were seen.*

*CTpan and CTmvp were predicted almost perfectly. Nearly all errors were between*

*the leading edge and infiltrating tumour (LE recall 0.79, IT recall 0.71), which*

*are neighbouring zones. Accuracy per held-out tumour ranged from 0.75 to 1.00.*



*!\[Confusion matrix](figures/confusion.png)*



*The highest-weighted genes for CTpan were hypoxia-related (VEGFA, HILPDA, DDIT3,*

*ENO2). Leading-edge genes included brain-expressed genes (GJB6, VIP, SV2B),*

*consistent with normal brain tissue at the tumour edge. These lists come from*

*one model fitted on all samples and are descriptive only.*



*### 2. JAK-STAT target gene score across regions*

*A JAK-STAT score was calculated per sample as the mean z-score of the 87 genes*

*in the MSigDB Hallmark IL-6/JAK/STAT3 set, then averaged per tumour and region.*

*Each region was compared with CT using a paired Wilcoxon test within tumours,*

*with Holm correction.*



*| Region vs CT | Tumours | Median difference | Holm-adjusted p |*

*|---|---|---|---|*

*| LE | 8 | -0.36 | 0.23 |*

*| IT | 8 | -0.03 | 0.64 |*

*| CTpan | 8 | +0.11 | 0.23 |*

*| CTmvp | 9 | +0.51 | 0.016 |*



*The score was higher in microvascular proliferation than in cellular tumour in*

*all 9 tumours. No other region differed significantly, but with 8 to 9 tumours*

*the test has low power.*



*!\[JAK-STAT score by region](figures/scores\_by\_region.png)*



*### 3. Does the JAK-STAT score track a mesenchymal signature, and is this immune cells?*

*The JAK-STAT score was compared with a mesenchymal signature (Wang et al. 2017,*

*Table S1, Class 1: 50 genes listed, 49 used after removing IL6, which is also in*

*the JAK-STAT set). Macrophage markers (AIF1, CD68, ITGAM) were used as controls.*

*Spearman correlations are across the 122 samples. Confidence intervals are*

*bootstrapped over tumours.*



*| Comparison | Spearman rho | 95% CI |*

*|---|---|---|*

*| JAK-STAT vs mesenchymal (raw) | 0.89 | |*

*| JAK-STAT vs macrophage markers | 0.71 | |*

*| JAK-STAT vs mesenchymal, controlling for macrophage markers | 0.80 | 0.62 to 0.90 |*

*| Same, with tumour means removed | 0.84 | 0.64 to 0.92 |*



*The two scores rose together, and the association stayed strong after*

*controlling for macrophage markers and for differences between tumours. Both were*

*highest in microvascular proliferation and around necrosis, and lowest in the*

*leading edge and infiltrating tumour.*



*To test whether this was only a difference between regions, the partial*

*correlation (controlling for macrophage markers) was repeated within each region:*



*| Region | Samples | Partial rho |*

*|---|---|---|*

*| LE | 19 | 0.60 |*

*| IT | 24 | 0.56 |*

*| CT | 30 | 0.33 |*

*| CTpan | 24 | 0.65 |*

*| CTmvp | 25 | 0.86 |*



*The correlation was positive in all five regions, strongest in microvascular*

*proliferation and weakest in cellular tumour, so the link is not only a gradient*

*between regions. Samples within a region come from the same 10 tumours and are*

*not independent, so no p-values are reported for these estimates.*



*!\[JAK-STAT vs mesenchymal score](figures/jakstat\_vs\_mes.png)*



*Macrophage markers are only a partial control for immune cell content, and bulk*

*RNA cannot show that both signals come from the same cell type. Several*

*mesenchymal genes (for example collagens) can also be expressed by vessel-*

*associated cells in microvascular proliferation. The two signatures share*

*biology, such as inflammation and hypoxia, so the result shows that they*

*co-vary, not that JAK-STAT signalling drives the mesenchymal state.*



## Limitations

\- Ten tumours from one study, with no independent validation set.

\- Samples from the same tumour are not independent. Testing is by tumour where

&#x20; possible, but confidence intervals are wide.

\- The data providers normalised expression across all samples before release.

\- Bulk RNA from microdissected tissue mixes tumour, immune, vascular and normal

&#x20; brain cells. Marker genes only partly control for this.

\- The pathway score reflects target gene RNA levels, not signalling activity

&#x20; (for example STAT3 phosphorylation).

\- No treatment or survival analysis.

\- This is a personal learning project, not a biomarker study.

## Data and Credit

Ivy Glioblastoma Atlas Project (Puchalski et al., Science 2018; GEO GSE107559).

Gene sets: MSigDB Hallmark. Mesenchymal signature: Wang et al., Cancer Cell 2017.

## How to run

Open `gbm\_region\_classifier.ipynb` in Google Colab and choose Runtime > Run all.
Or locally: `pip install -r requirements.txt`, then `jupyter notebook`.

