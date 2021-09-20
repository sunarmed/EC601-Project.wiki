# Introduction 
Glioblastoma (GBM), commonly known as malignant brain tumor[3], is a severe symptom of brain cancer. Its complete name is Glioblastoma Multiforme. Once diagnosed from radiology, the patient still need lengthy genetic tests before an effective treatment plan is made. GBM is deadly. While in average a patient cannot last more than a year, those few weeks of genetic analysis seems like a mental torture for both the doctors and the patient. This project aims at the acceleration of such decision. To be more specific, we want to recognize genome-type of a tumor from its Magnetic Resonance Imaging (MRI) image. A database of GBM image is collected from Kaggle Competition website[1]. 

## Problem Definition
Given a training dataset of MRI image of GBM, train and tune a machine learning model to predict the MGMT genome-type of the tumor in a separated testing dataset, and finally submit the result. 

# Background 
## Diagnosis and Prognosis

According to NCCN (National Comprehensive Cancer Network) Guideline for Glioblastoma pathology (it's not a public document, but is reported by my friend, a neurosurgeon in Taiwan), once a glioblastoma case is confirmed, further analysis are suggested to determined adjuvant treatment. 
* First, the age. if the patient is over 70 years of age, start the treatment using radiation therapy and chemotherapy.
* Second, Karnofsky Performance Scale (KPS). KPS measures the physical functional impairment. If KPS point is below 60, an adjuvant treatment is fixed.
* Third, the **genetic analysis of MGMT Promoter Status**. The neurosurgeon do the biopsy on the tumor and apply genetic sequencing on the sample. This is the last step of this category before the treatment plan is decided, and is the most time-consuming step. The now-existing fastest method is the kit made by Roche [4]. It takes 10 to 14 days to conclude the MGMT promoter analysis, and it may cost from $6000 to $10000. Other more affordable NGS (next generation sequencing) service (e.g. a genetic sequence company like SOFIVA [5] ) would take longer time.

GBM patients will suffer headache, dizziness, memory loss, language degradation, recognition impaired, sense abnormal, limb paralyze, seizure, or even coma depending on the severity and it has about 70% mortality within a year if not properly treated. And of course, the later the treatment begin, the shorter the life expectancy will be.

## Genetic Analysis
A diagnosis is incomplete without genetic analysis.  
* "MGMT (O^6-methylguanine-DNA methyltransferase) promoter methylation has become the most powerful molecular prognosticator in malignant gliomas"[6]
* "The MGMT status has become a parameter for stratification of patients with glioma within clinical trials"[6]

## Radiogenomics
_Radiogenomics_ or _imaging genomics_ is the technique to find the relationship between imaging phenotypes (what physical features an organism shows) and genotypes (how the gene is encoded). The author of [7] states that although there are limitation in such scenarios, it will arguably play a significant role in cancer research. The true value of radiogenomics is to make decision with very limited or incomplete medical data. 

# Expected Outcome
This project serves the same goal as radiogenomics. We want to help doctors make decision with MRI image only, without complicated genetic analysis. Hopefully, the prediction of single MRI image will take less than a minutes. And a high prediction accuracy will surely prolong patient's lifespan.
The on/off of the decisive factor, MGMT promoter status, is the only target to be classified. So random guess is 50%. I Hope to reach at least 90% accuracy. 

# Previous Work
A previous academic research "A fully automated artificial intelligence method for non-invasive, imaging-based identification of genetic alterations in glioblastomas" has demonstrated a feasible method to analyze GBM with machine learning technique. And its related gitbub is in the following link:
https://github.com/charan223/Brain-Tumor-Segmentation-using-Topological-Loss

# Proposed Project Schedule and Milestones
## Sprint 1 Due 10/11 
1. Find a powerful computing workstation
2. Setup a proper environment
3. Build a model from an existing project
4. Use the model as a baseline
5. Generate a automated testing script

## Sprint 2 Due 10/25
1. Train the baseline model
2. Make the baseline prediction
3. Study MRI working principles
4. Make reasonable perturbation on the parameters and see its effect on the prediction 

## Sprint 3 Due 11/08
1. Plot a visual graph of the model accuracy and parameter space
2. Collect other types of machine learning model
3. Compare the advantages of each models

## Sprint 4 Due 11/29
1. Possibly a new model structure
2. Train this new model 
3. Run prediction with the new model

## Sprint 5 Due 12/08
1. Human eye inspection on fail cases
2. Final Report

# Reference
* [1] [Kaggle RSNA-MICCAI Brain Tumor Radiogenomic Classification](https://www.kaggle.com/c/rsna-miccai-brain-tumor-radiogenomic-classification)
* [2] Yi-Tin Liu, neurosurgeon in NTU Hospital
* [3] [Mayo Clinic's Introduction to Glioblastoma](https://www.mayoclinic.org/diseases-conditions/glioblastoma/cdc-20350148)
* [4] [Tumor Profiling Kit by Roche ](https://rochesequencingstore.com/catalog/avenio-ctdna-expanded-kit-expanded-tumor-profiling/?fbclid=IwAR2e9YTXO4rkSyvaMuts47RUrdMWPpvksn3zIfRBKrDT51MEkTlhOKqyTVg)
* [5] [SOFIVA Cancer Scan](https://www.sofivagenomics.com.tw/zh-tw/Product/2/4/item/72?fbclid=IwAR35fNSP843Am9LcD6D4Rw8dZAAIOtZTb25dW9WTHJLTLVyMffGsslQ8Knk)
* [6] [A review paper in Nature Review Neurology in 2009](https://www.nature.com/articles/nrneurol.2009.197?fbclid=IwAR0udeJXNe0yMyk2Eyl2xL1flhJ8ELeqWzzcfDHGgKRqHGJvVtIuyRIro0I)
* [7] [Introduction to Radiogenomics](https://pubmed.ncbi.nlm.nih.gov/26250979/)
* [8] [GBM pathology](http://www2.cmu.edu.tw/~cmcmd/ctanatomy/clinical/gbm.html?fbclid=IwAR2tffACzHEfmYho-FFP2zJTmVeS_etdhSyoeD9vlljYBfrPPY2TS_N2mRU)
* [9] [A report on GBM in Health Magazine](https://www.commonhealth.com.tw/blog/2984)