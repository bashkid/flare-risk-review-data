# Per-study summaries

Summaries of the 123 primary studies included in the review *A Comparative Analysis of Data, Models, and Validation in Personalised Flare-Risk Prediction*. Each summary is written in our own words from the title and abstract of the study; 11 studies had no abstract in the database export: one (R0987) is summarised from its full text, and the other ten are limited to the title. The fields come from `included_studies.csv`; `n` and `Result` are the sample size and headline result (NR = not reported), and `Source` says whether they come from the abstract or the full text. The same content is in `study_summaries.csv`.

Diseases: AD atopic dermatitis, AIHA autoimmune haemolytic anaemia, axSpA axial spondyloarthritis, CD Crohn disease, GCA giant cell arteritis, IBD inflammatory bowel disease, IgAV IgA vasculitis, JIA juvenile idiopathic arthritis, LN lupus nephritis, PsA psoriatic arthritis, RA rheumatoid arthritis, SLE systemic lupus erythematosus, UC ulcerative colitis. Data: CR clinical record, SR self-report, W wearable; "model" marks a simulation study without patient data.

## Prediction studies (61)

### 1. Bifurcation analysis of a mathematical model of atopic dermatitis to determine patient-specific effects of treatments on dynamic phenotypes

`R0082` · 2018 · AD · data: model · n: NR · result: NR · cited in paper: no  
Journal of Theoretical Biology · [10.1016/j.jtbi.2018.04.002](https://doi.org/10.1016/j.jtbi.2018.04.002)

Bifurcation analysis of a mechanistic mathematical model of atopic dermatitis that links skin barrier, immune regulation and environmental stress. It identifies conditions for transitions between severity-related dynamic behaviours and simulates topical treatments and schedules to explore patient-specific treatment strategies. No patient data are used.

### 2. Model Predictive Control for Designing Proactive Therapy of Atopic Dermatitis

`R0105` · 2018 · AD · data: model · n: NR · result: NR · cited in paper: no  
2018 European Control Conference Ecc 2018 · [10.23919/ecc.2018.8550380](https://doi.org/10.23919/ecc.2018.8550380)

Applies model predictive control to a hybrid nonlinear model of atopic dermatitis to design personalised, proactive corticosteroid schedules from daily measurements of disease state. Simulations show the method can suggest schedules that keep moderate to severe symptoms under long-term control at low computational cost. No patient data are used.

### 3. Predicting Hospitalization and Outpatient Corticosteroid Use in Inflammatory Bowel Disease Patients Using Machine Learning

`R0113` · 2018 · IBD · data: CR · n: 20,368 · result: AUC 0.68; 0.85 · cited in paper: yes  
Inflammatory Bowel Diseases · [10.1093/ibd/izx007](https://doi.org/10.1093/ibd/izx007)

Retrospective study of 20,368 US Veterans with IBD predicting hospitalisation or outpatient corticosteroid use within six months as a flare surrogate. A random forest using longitudinal laboratory data reached an AUROC of 0.85 (0.87 with prior hospitalisation or steroid use), against 0.68 for baseline logistic regression. Age, albumin and platelets were leading predictors.

### 4. Predicting flare probability in rheumatoid arthritis using machine learning methods

`R0114` · 2018 · RA · data: CR · n: NR · result: AUC ~0.80 · cited in paper: yes  
Data 2018 Proceedings of the 7th International Conference on Data Science Technology and Applications · [10.5220/0006930501870192](https://doi.org/10.5220/0006930501870192)

Applied machine learning to the Utrecht Patient Oriented Database to predict rheumatoid arthritis flare within three months, aiming to support informed biologic tapering under different dose-reduction scenarios. The best models reached an AUC of about 0.80.

### 5. Assessment of a Deep Learning Model Based on Electronic Health Record Data to Forecast Clinical Outcomes in Patients With Rheumatoid Arthritis

`R0132` · 2019 · RA · data: CR · n: 820 · result: NR · cited in paper: no  
JAMA Network Open · [10.1001/jamanetworkopen.2019.0606](https://doi.org/10.1001/jamanetworkopen.2019.0606)

Prognostic study of 820 rheumatoid arthritis patients from a university hospital and a safety-net hospital using a longitudinal deep-learning model on structured EHR data to predict disease activity at the next visit. The model reached an AUROC of 0.91 at the training site and 0.74 when transferred to the other hospital; the last-score baseline was no better than chance.

### 6. Designing a system to predict inflammatory bowel disease flares using machine learning

`R0140` · 2019 · IBD · data: NR · n: NR · result: NR · cited in paper: no  
25th Americas Conference on Information Systems Amcis 2019 · no DOI

Conference paper (AMCIS 2019) on designing a machine-learning system to predict IBD flares. No abstract was available in the database export, so this summary is limited to the title.

### 7. Detection of Flares by Decrease in Physical Activity, Collected Using Wearable Activity Trackers in Rheumatoid Arthritis or Axial Spondyloarthritis: An Application of Machine Learning Analyses in Rheumatology

`R0141` · 2019 · RA, axSpA · data: W, SR · n: 155 · result: NR · cited in paper: no  
Arthritis Care and Research · [10.1002/acr.23768](https://doi.org/10.1002/acr.23768)

ActConnect study of 155 patients with rheumatoid arthritis or axial spondyloarthritis with three months of minute-level step data and weekly flare reports. After within-patient normalisation, a Bayesian machine-learning model detected patient-reported flares with 96% sensitivity and 97% specificity; the authors call the results pilot findings.

### 8. A Comparison of Machine Learning Approaches for Predicting the Progression of Crohn's Disease

`R0177` · 2020 · CD · data: CR · n: 804 · result: AUC 0.83 · cited in paper: yes  
2020 IEEE Student Conference on Research and Development Scored 2020 · [10.1109/scored50371.2020.9251019](https://doi.org/10.1109/scored50371.2020.9251019)

Compared logistic regression, support vector machines, random forests and neural networks for predicting flare in 804 Crohn disease patients with faecal calprotectin data from one teaching hospital. All performed well; logistic regression was best with 0.90 accuracy and an AUC of 0.83. Missing data and sample size limited the analysis.

### 9. Clinical and associated inflammatory biomarker features predictive of short-term outcomes in non-systemic juvenile idiopathic arthritis

`R0198` · 2020 · JIA · data: CR · n: 82 · result: AUC 0.83-0.88 · cited in paper: yes  
Rheumatology United Kingdom · [10.1093/rheumatology/kez615](https://doi.org/10.1093/rheumatology/kez615)

Prospective inception cohort of 82 children with non-systemic juvenile idiopathic arthritis. Random forests on 13 selected clinical and plasma-biomarker features at diagnosis predicted 18-month outcomes with AUCs of 0.83 to 0.88, better than clinical features alone (0.78 to 0.83).

### 10. Personalized prediction of daily eczema severity scores using a mechanistic machine learning model

`R0233` · 2020 · AD · data: SR · n: 59; 334 · result: RPS ~60% better · cited in paper: yes  
Clinical and Experimental Allergy · [10.1111/cea.13717](https://doi.org/10.1111/cea.13717)

Proof-of-principle mechanistic machine-learning model for daily atopic dermatitis severity, trained by Bayesian inference on daily scores and treatments from two studies of 59 and 334 children. In forward-chaining validation it predicted individual future scores and improved on a chance-level forecast by 60%, with patient-specific parameters for persistence and treatment response.

### 11. Advanced machine learning for predicting individual risk of flares in rheumatoid arthritis patients tapering biologic drugs

`R0256` · 2021 · RA · data: CR · n: 41 · result: AUC 0.81 · cited in paper: yes  
Arthritis Research and Therapy · [10.1186/s13075-021-02439-5](https://doi.org/10.1186/s13075-021-02439-5)

Used 135 visits of 41 rheumatoid arthritis patients from the RETRO biologic-withdrawal trial to predict flare within 14 weeks of each visit. A stacking ensemble reached an AUROC of 0.81 under nested cross-validation; dose reduction, DAS28, disease duration and inflammatory markers were the most important predictors.

### 12. Longitudinal Autonomic Nervous System Measures Correlate with Stress and Ulcerative Colitis Disease Activity and Predict Flare

`R0309` · 2021 · UC · data: W, SR · n: NR · result: NR · cited in paper: no  
Inflammatory Bowel Diseases · [10.1093/ibd/izaa323](https://doi.org/10.1093/ibd/izaa323)

Followed ulcerative colitis patients for nine months with four-weekly heart-rate-variability measurement by a wearable patch, regular blood and stool markers and surveys. Heart rate variability was associated with stress, symptoms, CRP and faecal calprotectin, and changed significantly before symptomatic or inflammatory flares.

### 13. Machine learning for prediction and risk stratification of lupus nephritis renal flare

`R0314` · 2021 · LN · data: CR · n: 1,694 · result: C-index 0.819 · cited in paper: yes  
American Journal of Nephrology · [10.1159/000513566](https://doi.org/10.1159/000513566)

Developed an XGBoost model and a simplified six-variable risk score to predict renal flare within five years in 1,694 patients with biopsy-proven lupus nephritis in remission. In internal validation the C-index was 0.819 for XGBoost and 0.746 for the simplified score, which also stratified flare risk.

### 14. Personalized prediction of disease activity in patients with rheumatoid arthritis using an adaptive deep neural network

`R0335` · 2021 · RA · data: CR · n: NR · result: Accuracy 75.6% · cited in paper: no  
Plos One · [10.1371/journal.pone.0252289](https://doi.org/10.1371/journal.pone.0252289)

Trained AdaptiveNet, a recurrent neural network for heterogeneous and missing data, on over 9,500 patients and 65,000 visits of the Swiss SCQM rheumatoid arthritis registry. It predicted active disease at the next visit with 75.6% accuracy (sensitivity 84%, specificity 62%) and outperformed classical models for numeric DAS28 forecasting.

### 15. Replicating prediction algorithms for hospitalization and corticosteroid use in patients with inflammatory bowel disease

`R0347` · 2021 · IBD · data: CR · n: 95,878 · result: AUC 0.66 · cited in paper: yes  
Plos One · [10.1371/journal.pone.0257520](https://doi.org/10.1371/journal.pone.0257520)

Replicated an IBD flare-prediction framework in Optum EHR data from 95,878 patients and 780,559 visits, predicting flare within six months. In validation, logistic regression reached an AUROC of 0.66 and random forest 0.80; previous flares, age, potassium and white cell count were important predictors.

### 16. A Calibrated Ensemble Algorithm to Address Data Heterogeneity in Machine Learning: An Application to Identify Severe SLE Flares in Lupus Patients

`R0371` · 2022 · SLE · data: CR · n: 1,541 visits · result: NR · cited in paper: no  
IEEE Access · [10.1109/access.2022.3149477](https://doi.org/10.1109/access.2022.3149477)

Proposes a calibrated ensemble algorithm to address data heterogeneity in machine learning, applied to identifying severe flares in systemic lupus erythematosus. No abstract was available in the database export, so this summary is limited to the title.

### 17. A Machine Learning Approach for Predicting Sustained Remission in Rheumatoid Arthritis Patients on Biologic Agents

`R0372` · 2022 · RA · data: CR · n: 367 · result: NR · cited in paper: no  
Journal of Clinical Rheumatology · [10.1097/rhu.0000000000001720](https://doi.org/10.1097/rhu.0000000000001720)

Longitudinal study of 367 rheumatoid arthritis patients starting a biologic at one tertiary centre, predicting sustained DAS28 remission at 24 months from baseline attributes. Extreme gradient boosting performed best (accuracy 72.7%), ahead of random forest, logistic regression and k-nearest neighbours.

### 18. Clinical characteristics and prognostic factors for Crohn's disease relapses using natural language processing and machine learning: a pilot study

`R0410` · 2022 · CD · data: CR · n: 5,938 · result: NR · cited in paper: no  
European Journal of Gastroenterology and Hepatology · [10.1097/meg.0000000000002317](https://doi.org/10.1097/meg.0000000000002317)

Multicentre retrospective study using natural language processing on EHR free text of 5,938 Crohn disease patients from eight Spanish hospitals. It described phenotypes and biologic use and built machine-learning relapse models ranking 25,000 variables; past relapses, age and some blood values ranked highest, but relapse prediction proved difficult.

### 19. EczemaPred: A computational framework for personalised prediction of eczema severity dynamics

`R0423` · 2022 · AD · data: SR · n: 347; 16 · result: Accuracy 71.8%; 60.2% · source: full text (result); otherwise abstract · cited in paper: yes  
Clinical and Translational Allergy · [10.1002/clt2.12140](https://doi.org/10.1002/clt2.12140)

Introduces EczemaPred, a framework of Bayesian state-space models for personalised prediction of atopic dermatitis severity (PO-SCORAD and its items). Validated on two datasets of 347 patients (twice-weekly scores) and 16 patients (daily scores), it outperformed standard time-series models such as a mixed-effect autoregressive model; it is available as an R package.

### 20. Machine Learning Applied to Patient-Reported Outcomes to Classify Physician-Derived Measures of Rheumatoid Arthritis Disease Activity

`R0445` · 2022 · RA · data: SR · n: 494 · result: NR · cited in paper: no  
Acr Open Rheumatology · [10.1002/acr2.11499](https://doi.org/10.1002/acr2.11499)

Used data from a pragmatic trial of 494 rheumatoid arthritis patients starting intravenous golimumab or infliximab to classify low disease activity by CDAI from patient-reported outcomes. Random forests performed best, with about 80% accuracy; PROMIS pain, function and social participation measures were key features.

### 21. Minimal disease activity (MDA) in patients with recent-onset psoriatic arthritis: predictive model based on machine learning

`R0452` · 2022 · PsA · data: CR · n: 158 · result: NR · cited in paper: no  
Arthritis Research and Therapy · [10.1186/s13075-022-02838-2](https://doi.org/10.1186/s13075-022-02838-2)

Multicentre prospective two-year study of 158 patients with recent-onset psoriatic arthritis. A random forest with SHAP explanations predicted minimal disease activity at follow-up, with 85.9% correct classifications; global pain, disease impact (PsAID), patient global assessment and HAQ function were the strongest predictors.

### 22. Patient-Reported Outcome and Clinical Scores Are Equally Accurate in Predicting Mucosal Healing in Ulcerative Colitis: A Prospective Study

`R0465` · 2022 · UC · data: SR · n: NR · result: NR · cited in paper: no  
Digestive Diseases and Sciences · [10.1007/s10620-021-07178-w](https://doi.org/10.1007/s10620-021-07178-w)

Prospective study comparing patient-reported outcomes with clinical scores for predicting mucosal healing in ulcerative colitis; the title reports both as equally accurate. No abstract was available in the database export, so this summary is limited to the title.

### 23. Patient-Reported Outcomes and Risk of Hospitalization and Readmission in Patients with Inflammatory Bowel Diseases

`R0466` · 2022 · IBD · data: SR · n: NR · result: NR · cited in paper: no  
Digestive Diseases and Sciences · [10.1007/s10620-021-07082-3](https://doi.org/10.1007/s10620-021-07082-3)

Study of whether patient-reported outcomes predict hospitalisation and readmission in inflammatory bowel disease. No abstract was available in the database export, so this summary is limited to the title.

### 24. Prediction of flare following remission and treatment withdrawal in early rheumatoid arthritis: post hoc analysis of a phase IIIb trial with abatacept

`R0475` · 2022 · RA · data: CR · n: 172 · result: NR · cited in paper: no  
Arthritis Research and Therapy · [10.1186/s13075-022-02735-8](https://doi.org/10.1186/s13075-022-02735-8)

Post hoc analysis of the AVERT abatacept trial: 172 early rheumatoid arthritis patients in DAS28 remission stopped all treatment. Flares occurred in 58% by six months and 66% by twelve. Higher HAQ disability and MRI erosion scores at withdrawal independently predicted flare.

### 25. Using real-world data to dynamically predict flares during tapering of biological DMARDs in rheumatoid arthritis: development, validation, and potential impact of prediction-aided decisions

`R0513` · 2022 · RA · data: CR · n: NR · result: AUC 0.76; 0.68 external · cited in paper: yes  
Arthritis Research and Therapy · [10.1186/s13075-022-02751-8](https://doi.org/10.1186/s13075-022-02751-8)

Developed a joint latent class model to predict flare within three months during biologic tapering in rheumatoid arthritis, using routine-care data from 279 treatment courses at two clinics. The AUC was 0.76 in cross-validation and 0.68 in external validation on the DRESS trial; simulated use as a decision aid reduced flares from 1.21 to 0.75 over 18 months.

### 26. Validity of Machine Learning in Predicting Giant Cell Arteritis Flare After Glucocorticoids Tapering

`R0515` · 2022 · GCA · data: CR · n: 107 · result: AUC 0.76 · cited in paper: yes  
Frontiers in Immunology · [10.3389/fimmu.2022.860877](https://doi.org/10.3389/fimmu.2022.860877)

Retrospective study of 107 giant cell arteritis patients predicting relapse within three months of glucocorticoid tapering. After XGBoost-based variable selection (diabetes, polymyalgia rheumatica and baseline ESR), random forest performed best with 71.4% accuracy and an AUROC of 0.76.

### 27. An AI-Powered Clinical Decision Support System to Predict Flares in Rheumatoid Arthritis: A Pilot Study

`R0533` · 2023 · RA · data: CR · n: NR · result: AUC 0.80 · cited in paper: yes  
Diagnostics · [10.3390/diagnostics13010148](https://doi.org/10.3390/diagnostics13010148)

Pilot of Rheuma Care Manager, a clinical decision support system with an AI flare-risk tool for rheumatoid arthritis built from routine data. The tool reached an AUROC of 0.80. Five physicians assessed ten patient vignettes with and without it; access increased decision confidence and agreement, and usability was rated good.

### 28. Machine Learning Approaches to Classify Self-Reported Rheumatoid Arthritis Health Scores Using Activity Tracker Data: Longitudinal Observational Study

`R0579` · 2023 · RA · data: W, SR · n: 219 · result: AUC 0.637-0.750 · source: full text (n and result); otherwise abstract · cited in paper: yes  
Jmir Formative Research · [10.2196/43107](https://doi.org/10.2196/43107)

Built a random forest and a hidden Markov model to classify weekly patient-reported outcome scores from Fitbit data in a rheumatoid arthritis cohort. The hidden Markov model, which uses correlation between successive weeks, outperformed the random forest; the highest AUC was 0.750.

### 29. Moderate-High Disease Activity in Patients with Recent-Onset Psoriatic Arthritis—Multivariable Prediction Model Based on Machine Learning

`R0585` · 2023 · PsA · data: CR · n: 158 · result: Sensitivity 98% · cited in paper: yes  
Journal of Clinical Medicine · [10.3390/jcm12030931](https://doi.org/10.3390/jcm12030931)

Multicentre prospective study of 158 patients with recent-onset psoriatic arthritis predicting moderate-to-high disease activity (DAPSA above 14) over two years. Logistic regression, random forest and XGBoost reached high validity, notably 98% sensitivity; PsAID score, tender joints, physical activity and sex were predictors.

### 30. Predictors of flare-related inpatient or emergency department stay in systemic lupus erythematosus: A real-world analysis of Medicaid claims in the United States

`R0599` · 2023 · SLE · data: CR · n: 8,083 · result: OR 2.19 (prior ED visits) · cited in paper: yes  
Journal of Managed Care and Specialty Pharmacy · [10.18553/jmcp.2024.30.1.61](https://doi.org/10.18553/jmcp.2024.30.1.61)

Retrospective Medicaid claims study of 8,083 patients with systemic lupus erythematosus; 38% had a flare requiring inpatient or emergency care in the following year. Prior emergency visits (OR 2.19), neurological disorders, Black race, kidney disease and opioid use raised the odds, while progression to biologics lowered them.

### 31. Serological Biomarker-Based Machine Learning Models for Predicting the Relapse of Ulcerative Colitis

`R0609` · 2023 · IBD · data: CR · n: 292 · result: AUC 0.889 · cited in paper: yes  
Journal of Inflammation Research · [10.2147/jir.s423086](https://doi.org/10.2147/jir.s423086)

Cohort of 292 ulcerative colitis patients with serological markers at hospital discharge, comparing four machine-learning models to predict relapse. Random forest performed best, with a test AUC of 0.889; age, haemoglobin, white cell count and platelet distribution width were most influential.

### 32. Classifying Self-Reported Rheumatoid Arthritis Flares Using Daily Patient-Generated Data From a Smartphone App: Exploratory Analysis Applying Machine Learning Approaches

`R0668` · 2024 · RA · data: SR · n: 20 · result: AUC 0.82 · cited in paper: yes  
Jmir Formative Research · [10.2196/50679](https://doi.org/10.2196/50679)

Exploratory analysis of the REMORA app: 20 rheumatoid arthritis patients reported daily symptoms and weekly flares for about three months. Classifiers used symptom summaries of the preceding week; elastic-net logistic regression reached the highest AUC (0.82). At 80% specificity, sensitivity was 0.60, showing the trade-offs for clinical use.

### 33. Deep learning model to predict lupus nephritis renal flare based on dynamic multivariable time-series data

`R0683` · 2024 · LN · data: CR · n: 1,694 · result: C-index 0.897 · cited in paper: yes  
BMJ Open · [10.1136/bmjopen-2023-071821](https://doi.org/10.1136/bmjopen-2023-071821)

Single-centre retrospective cohort of 1,694 lupus nephritis patients from the Nanjing registry. An interpretable LSTM with attention over dynamic time-series data predicted renal relapse with a C-index of 0.897, outperforming models using only remission-time variables; urinary protein, albumin and C3 gained importance over time.

### 34. Development of Time-Aggregated Machine Learning Model for Relapse Prediction in Pediatric Crohn's Disease

`R0686` · 2024 · CD · data: CR · n: 180 · result: AUC 0.89 · cited in paper: yes  
Clinical and Translational Gastroenterology · [10.14309/ctg.0000000000000794](https://doi.org/10.14309/ctg.0000000000000794)

Retrospective study of 180 children with Crohn disease using laboratory and demographic data at several time points to predict relapse over different time windows. The best setting, a three-month window at the three-month time point, reached an AUROC of 0.89; CRP and lymphocyte fraction were important.

### 35. Enhanced Prediction Of Rheumatoid Arthritis Flares Through Ensemble Learning Methods

`R0696` · 2024 · RA · data: NR · n: NR · result: NR · cited in paper: no  
2nd IEEE International Conference on Advances in Information Technology Icait 2024 Proceedings · [10.1109/icait61638.2024.10690666](https://doi.org/10.1109/icait61638.2024.10690666)

Proposes ensemble learning (random forest, gradient boosting, AdaBoost and stacking) for predicting rheumatoid arthritis flares from clinical, imaging, genetic and patient-reported data. The abstract reports superior performance without numbers or cohort size; CRP, ESR, age and disease duration were the most important features.

### 36. Occurrence and Prediction of Flare After Tapering of Tumor Necrosis Factor Inhibitors in Patients With Axial Spondyloarthritis

`R0737` · 2024 · axSpA · data: CR · n: NR · result: NR · cited in paper: no  
Journal of Rheumatology · [10.3899/jrheum.2023-0495](https://doi.org/10.3899/jrheum.2023-0495)

Study of 108 axial spondyloarthritis patients in remission tapering TNF inhibitors to discontinuation by guideline over two years. Almost all (99%) flared, but over half not before reaching one-third dose or less. A higher baseline physician global score independently predicted flare; changes before tapering did not.

### 37. Predicting Flare in Patients With Rheumatoid Arthritis in Biologic Induced Remission, on Tapering, and on Stable Therapy

`R0750` · 2024 · RA · data: CR · n: 123 · result: AUROC 0.890; 0.899 · cited in paper: yes  
Acr Open Rheumatology · [10.1002/acr2.11656](https://doi.org/10.1002/acr2.11656)

Study of 123 rheumatoid arthritis patients in stable biologic-induced remission, 63 of whom chose tapering. Flare was more common with tapering (37% vs 20%). Lower regulatory T cells and higher inflammation markers predicted flare on tapering (AUROC 0.890), and pain and ultrasound inflammation predicted flare on stable therapy (AUROC 0.899).

### 38. Prognostic modeling in early rheumatoid arthritis: reconsidering the predictive role of disease activity scores

`R0755` · 2024 · RA · data: CR · n: 397 · result: AUC 0.64-0.88 · cited in paper: yes  
Clinical Rheumatology · [10.1007/s10067-024-06946-z](https://doi.org/10.1007/s10067-024-06946-z)

Prospective early rheumatoid arthritis cohort of 397 patients treated to target over 20 years, modelling functional status (mHAQ) at baseline, 12 and 18 months and over time. Discrimination ranged from an AUC of 0.64 to 0.88. Baseline mHAQ and patient-reported outcomes were the most consistent predictors; tender and swollen joint counts related to future function in opposite directions.

### 39. Which extra-renal flare is 'difficult to treat' in systemic lupus erythematosus? A one-year longitudinal study comparing traditional and machine learning approaches

`R0796` · 2024 · SLE · data: CR · n: 420 · result: 17 of 79 flares · cited in paper: yes  
Rheumatology United Kingdom · [10.1093/rheumatology/kead166](https://doi.org/10.1093/rheumatology/kead166)

One-year study of 79 extra-renal flares among 420 lupus patients, clustering flares by baseline features and training a machine-learning model to predict difficult-to-treat flares at admission. Seventeen flares (21.5%) were difficult to treat and received more glucocorticoid; not reaching low disease activity at three months was the only independent clinical predictor.

### 40. A Digital Twin Framework for Predictive Modeling and Intervention Optimization in Inflammatory Bowel Disease

`R0799` · 2025 · IBD · data: CR · n: 10,286 · result: 30% simulated risk drop · cited in paper: yes  
2025 IEEE MIT Undergraduate Research Technology Conference Urtc 2025 Conference Proceedings · [10.1109/urtc68753.2025.11533070](https://doi.org/10.1109/urtc68753.2025.11533070)

Builds a digital-twin framework for IBD from 10,286 UK Biobank participants with known or suspected IBD, using a variational autoencoder over biomarkers, polygenic scores, lifestyle, medication and history. Downstream networks predicted flare risk and biomarker trends, and simulated personalised interventions reduced predicted flare risk by up to 30%; all effects are simulated.

### 41. A fair machine learning model to predict flares of systemic lupus erythematosus

`R0808` · 2025 · SLE · data: CR · n: 28,433 · result: AUC 0.54-0.67 · cited in paper: yes  
JAMIA Open · [10.1093/jamiaopen/ooaf072](https://doi.org/10.1093/jamiaopen/ooaf072)

FLAME: retrospective cohort of 28,433 lupus patients at University of Florida Health linked to 675 contextual social-determinant variables, predicting three-month flare risk. The combined model reached an AUROC of 0.66, the clinical-only model 0.67 and the social-determinants-only model 0.54; fairness checks found no significant bias across racial and ethnic groups.

### 42. Causal Representation Learning for Predicting Autoimmune Disease Progression From Longitudinal Multimodal Clinical Data

`R0860` · 2025 · RA, SLE · data: CR · n: 2,000 · result: AUC 0.867 · source: full text (n and result); otherwise abstract · cited in paper: yes  
IEEE Access · [10.1109/access.2025.3598276](https://doi.org/10.1109/access.2025.3598276)

Proposes a causal deep-learning framework combining a temporal transformer with a structural-causal-model counterfactual module to predict disease progression and flares in lupus and rheumatoid arthritis from EHR, laboratory and immunological data. The abstract reports that it outperforms deep-learning baselines but gives no cohort size or numbers.

### 43. Construction of a predictive model for relapse of primary autoimmune hemolytic anemia: a retrospective cohort study

`R0874` · 2025 · AIHA · data: CR · n: 232 · result: C-index 0.852 · cited in paper: yes  
Annals of Medicine · [10.1080/07853890.2025.2506482](https://doi.org/10.1080/07853890.2025.2506482)

Retrospective two-centre study of 232 patients with primary autoimmune haemolytic anaemia, building a one-year relapse nomogram after remission from five LASSO-selected variables. The C-index was 0.852 (0.829 after bootstrap validation) and the ROC area 0.846.

### 44. Machine learning-assisted screening of clinical features for predicting difficult-to-treat rheumatoid arthritis

`R0963` · 2025 · RA · data: CR · n: NR · result: AUC 0.656-0.832 · cited in paper: yes  
Scientific Reports · [10.1038/s41598-025-18298-y](https://doi.org/10.1038/s41598-025-18298-y)

ATTRA registry study comparing 641 patients who met the EULAR difficult-to-treat rheumatoid arthritis definition with 1,825 in sustained remission, out of 8,543. Machine-learning models predicted difficult-to-treat status up to one year in advance with AUCs of 0.656 to 0.832; disease activity measures, HAQ and treatment duration were key.

### 45. Personalized prediction of psoriasis relapse post-biologic discontinuation: a machine learning-driven population cohort study

`R0985` · 2025 · Psoriasis · data: CR · n: 597 · result: NR · cited in paper: no  
Journal of Dermatological Treatment · [10.1080/09546634.2025.2480743](https://doi.org/10.1080/09546634.2025.2480743)

Population cohort of 597 psoriasis patients in remission on biologics (534 derivation, 63 validation), predicting relapse after biologic discontinuation. Boruta selection and Cox regression gave a nomogram and online calculator with anxiety, disease duration, prior biologics and treatment response as predictors; the abstract reports good accuracy without numbers.

### 46. Physiological Data Collected From Wearable Devices Identify and Predict Inflammatory Bowel Disease Flares

`R0987` · 2025 · IBD · data: W, SR · n: 309 · result: AUC 0.96-0.99 · source: full text (n and result); otherwise abstract · cited in paper: yes  
Gastroenterology · [10.1053/j.gastro.2024.12.024](https://doi.org/10.1053/j.gastro.2024.12.024)

IBD Forecast Study of 309 people with Crohn disease or ulcerative colitis across the United States, who wore Apple Watch, Fitbit or Oura devices and reported daily symptoms, with CRP, ESR and calprotectin from routine care. Heart-rate variability, heart rate and steps differed between flare and remission, and models flagged flares up to 49 days ahead with AUCs of 0.96 to 0.99. Summarised from the full text, as no abstract was in the export.

### 47. Prediction of 1-Year Activity in Systemic Lupus Erythematosus: Hierarchical Machine Learning Approach

`R0992` · 2025 · SLE · data: CR · n: 262 · result: AUC 0.696-0.743 · cited in paper: yes  
Jmir Formative Research · [10.2196/70200](https://doi.org/10.2196/70200)

Hierarchical machine-learning model predicting 12-month lupus activity (hospitalisation, new organ domain or major manifestation) from 5,962 contacts of 262 patients at one Italian hospital. Cascading a decision tree after a random forest raised the AUROC from 0.696 to 0.743; 15 of 185 features were most influential.

### 48. Predictors of Flares and Disease Severity in Patients With Atopic Dermatitis Using Machine Learning

`R0995` · 2025 · AD · data: SR · n: 878 · result: NR · cited in paper: no  
JAMA Dermatology · [10.1001/jamadermatol.2025.2073](https://doi.org/10.1001/jamadermatol.2025.2073)

Danish Skin Cohort study of 878 adults with atopic dermatitis. The number of flares reported in 2022 was associated with worse patient-reported severity and quality of life in 2023, and boosted random forests ranked flare severity, duration and number among the strongest predictors of later severity.

### 49. Advancing Predictive Modeling of Inflammatory Bowel Disease (IBD) Flares: A Data-Driven Approach Using Lifestyle and Psychosocial Factors from a Remote Monitoring Platform

`R1096` · 2026 · IBD · data: SR · n: 429 · result: AUC 0.77 · cited in paper: yes  
Digestive Diseases and Sciences · [10.1007/s10620-026-09750-8](https://doi.org/10.1007/s10620-026-09750-8)

Developed group-LASSO logistic regression models for IBD flares in 429 patients of the myIBDcoach remote-monitoring platform. Adding lifestyle and psychosocial patient-reported data to baseline clinical variables raised accuracy from 63% to 71% and ROC-AUC from 0.65 to 0.77.

### 50. Development of a LASSO-based machine learning model for relapse prediction in lupus nephritis

`R1175` · 2026 · LN · data: CR · n: 831 · result: C-index 0.75 · cited in paper: yes  
Lupus Science and Medicine · [10.1136/lupus-2026-002003](https://doi.org/10.1136/lupus-2026-002003)

Single-centre cohort of 831 lupus nephritis patients with renal biopsy, 27% of whom relapsed. LASSO-Cox selection gave a model with 24-hour proteinuria, SLEDAI-2K, low C3 and remission within 12 months, applied at 12 months after biopsy; the bootstrap-corrected C-index was 0.75.

### 51. Enhancing Autoimmune Disease Prediction Through Structured Multivariate Clinical Modeling

`R1199` · 2026 · SLE, RA · data: CR · n: 14,500 · result: NR · cited in paper: no  
2026 10th International Conference on Electronics, Communication and Aerospace Technology (ICECA) · [10.1109/iceca70594.2026.11790085](https://doi.org/10.1109/iceca70594.2026.11790085)

Conference paper on structured multivariate clinical modelling to predict autoimmune disease (lupus and rheumatoid arthritis). No abstract was available in the database export, so this summary is limited to the title.

### 52. Explainable machine learning for predicting disease flares in axial spondyloarthritis: A real-world electronic health record-based pilot study

`R1203` · 2026 · axSpA · data: CR · n: 282 · result: AUROC 0.845; 0.773 · cited in paper: yes  
Digital Health · [10.1177/20552076261433513](https://doi.org/10.1177/20552076261433513)

Retrospective single-centre pilot of 282 axial spondyloarthritis patients using 98 EHR-derived predictors in time-series windows to forecast flares 3 to 12 months ahead. A LightGBM model reached an AUROC of 0.845 at three months and 0.773 at twelve, with wide confidence intervals; SHAP highlighted comorbidity burden, BASDAI and CRP deviation.

### 53. Explainable machine learning-based prediction of psoriatic arthritis flares using heterogenous real-world data for personalised patient care

`R1204` · 2026 · PsA · data: CR · n: 926 · result: AUROC 0.94-0.75 · source: full text (n); otherwise abstract · cited in paper: yes  
Methods · [10.1016/j.ymeth.2025.10.010](https://doi.org/10.1016/j.ymeth.2025.10.010)

Explainable multimodal framework for psoriatic arthritis flares combining structured electronic patient records with GP referral letters processed by large language models. Gradient-boosting models reached an AUROC of 0.94 three months ahead, falling to 0.75 at twelve months; the letters added little alone but helped in an ensemble.

### 54. FedFlares: Federated Multimodal Learning for Early SLE Flare Prediction

`R1209` · 2026 · SLE · data: CR, W · n: 730 · result: AUROC 0.93 · cited in paper: yes  
Dtisd 2026 2026 International Conference on Digital Transformation Innovation and Sustainable Development Smart Change for Sustainable Future Conference Proceedings · [10.1109/dtisd69661.2026.11668329](https://doi.org/10.1109/dtisd69661.2026.11668329)

FedFlares, a privacy-preserving federated framework combining FEDformer temporal modelling with a graph neural network, for 30-day lupus flare prediction from clinical, laboratory and wearable time series across sites. On 730 patients and 12,040 visits it reached an AUROC of 0.93 and outperformed centralised Transformer and standard federated baselines.

### 55. PCMS-4X: A Women-Centric, Explainable Smart-Toilet Consumer Electronic System for Hormone-Aware Gut-Immune Profiling and Early Warning of Psoriasis Flares

`R1283` · 2026 · Psoriasis · data: W · n: NR · result: NR · cited in paper: no  
IEEE Transactions on Consumer Electronics · [10.1109/tce.2026.3761104](https://doi.org/10.1109/tce.2026.3761104)

Describes PCMS-4X, a women-centred, explainable smart-toilet consumer electronic system for hormone-aware gut-immune profiling and early warning of psoriasis flares. No abstract was available in the database export, so this summary is limited to the title.

### 56. Predicting Rheumatoid Arthritis Flares Using Wearable Device Data: Deep Learning Study

`R1300` · 2026 · RA · data: W · n: 49 · result: AUROC 0.95 (7 days) · cited in paper: yes  
Journal of Medical Internet Research · [10.2196/95089](https://doi.org/10.2196/95089)

Prospective cohort of 49 rheumatoid arthritis patients with 5,624 days of Apple Watch, Fitbit or Oura data linked to patient-reported outcomes and CRP. Deep-learning models outperformed classical ones; seven days ahead, transformers reached ROC-AUCs of 0.95 for symptomatic and inflammatory flares, using a time-ordered within-participant split.

### 57. Predicting Rheumatoid Arthritis Severity Using K-Nearest Neighbors (KNN) and Patient History Data

`R1301` · 2026 · RA · data: CR · n: NR · result: NR · cited in paper: no  
Aip Conference Proceedings · [10.1063/5.0322789](https://doi.org/10.1063/5.0322789)

Proposes a k-nearest-neighbours model to predict rheumatoid arthritis severity from EHR-derived patient history (demographic, clinical and laboratory data) with feature selection. The abstract reports high accuracy over baselines but gives no cohort size or numbers.

### 58. Predicting ankylosing spondylitis disease activity via patient-reported outcome measures: Building prediction models based on machine learning

`R1302` · 2026 · axSpA · data: SR · n: 389 · result: AUROC 0.930 · cited in paper: yes  
Plos One · [10.1371/journal.pone.0353486](https://doi.org/10.1371/journal.pone.0353486)

Registry study of 389 patients with ankylosing spondylitis (axial spondyloarthritis) from a Chinese registry, predicting ASDAS-CRP disease activity from patient-reported and clinician-recorded measures. Of ten feature-selection and classifier combinations, FSOR with a support vector machine performed best (AUROC 0.930 in validation).

### 59. Predicting disease flares in axial spondyloarthritis using different machine learning models in the METEOR-SpA registry

`R1303` · 2026 · axSpA · data: CR · n: 1,167 · result: AUC 0.72; 0.63 external · cited in paper: yes  
Rmd Open · [10.1136/rmdopen-2026-007147](https://doi.org/10.1136/rmdopen-2026-007147)

METEOR-SpA registry study of 1,167 axial spondyloarthritis patients on biologics, predicting flare at the next six-month visit. A ridge logistic regression with eight routine predictors reached a ROC-AUC of 0.72 in patient-grouped cross-validation and 0.63 on external validation in the GLAS cohort, with modest net benefit.

### 60. Predicting relapse in paediatric IgA vasculitis in the era of machine learning: an explainable hybrid ensemble model

`R1304` · 2026 · IgAV · data: CR · n: 653 · result: AUC 0.750 · cited in paper: yes  
Rheumatology · [10.1093/rheumatology/keag533](https://doi.org/10.1093/rheumatology/keag533)

Retrospective cohort of 653 children with IgA vasculitis, 18% of whom relapsed. A hybrid ensemble of random forest, AdaBoost and extra trees achieved the best AUROC (0.750), with older age, higher PVAS, female sex and abnormal urinalysis as main predictors; a nomogram supports individual risk estimates.

### 61. Preventing relapse in ulcerative colitis remission maintenance: machine learning prediction and reinforcement-learning herbal prescription optimization with external validation

`R1310` · 2026 · UC · data: CR · n: 1,181 · result: AUROC 0.783; 0.710 external · cited in paper: yes  
Frontiers in Medicine · [10.3389/fmed.2026.1911189](https://doi.org/10.3389/fmed.2026.1911189)

Development cohort of 1,181 ulcerative colitis patients on herbal maintenance therapy and an external cohort of 96, predicting 52-week relapse. Calibrated logistic regression reached an AUROC of 0.783 internally and 0.710 externally; a reinforcement-learning policy for herbal dose adjustment was evaluated off-policy only.

## Monitoring studies (46)

### 62. Self-assessment of Rheumatoid arthritis disease activity using a smartphone application: Development and 3-month feasibility study

`R0032` · 2016 · RA · data: W, SR · cited in paper: no  
Methods of Information in Medicine · [10.3414/me14-01-0106](https://doi.org/10.3414/me14-01-0106)

Feasibility study of a smartphone self-assessment system in rheumatoid arthritis. Nine patients used the app daily for three months; a model estimated DAS28 from their inputs and gave feedback. App-estimated activity correlated well with clinician-measured DAS28 at monthly visits, and most participants rated the system easy and useful.

### 63. Evidence of Bidirectional Associations between Perceived Stress and Symptom Activity: A Prospective Longitudinal Investigation in Inflammatory Bowel Disease

`R0047` · 2017 · IBD · data: CR · cited in paper: no  
Inflammatory Bowel Diseases · [10.1097/mib.0000000000001040](https://doi.org/10.1097/mib.0000000000001040)

Population-based prospective study of 417 people with IBD assessed at 0, 3 and 6 months. Perceived stress and symptom activity predicted each other over time, showing a bidirectional relation, but stress was not related to change in intestinal inflammation measured by faecal calprotectin.

### 64. Flares assessed weekly in patients with rheumatoid arthritis or axial spondyloarthritis and relationship with physical activity measured using a connected activity tracker: A 3-month study

`R0049` · 2017 · RA · data: W, SR · cited in paper: no  
Rmd Open · [10.1136/rmdopen-2017-000434](https://doi.org/10.1136/rmdopen-2017-000434)

ActConnect study of 170 patients with rheumatoid arthritis or axial spondyloarthritis followed for three months with an activity tracker and weekly flare questions. Flares were reported in 28% of weeks and most lasted three days or less. Flares lasting more than three days were linked to 12% to 21% fewer daily steps.

### 65. Monitoring-based model for personalizing the clinical process of crohn’s disease

`R0063` · 2017 · IBD · data: CR · cited in paper: no  
Sensors Switzerland · [10.3390/s17071570](https://doi.org/10.3390/s17071570)

Proposes a monitoring-based model for personalising the care of Crohn disease, built on control, personalisation and monitoring information flows. A service-based architecture and prototype integrate devices that monitor the patient and environment, with AI algorithms to reduce clinician review workload. Validation is functional only.

### 66. Disease Activity Patterns Recorded Using a Mobile Monitoring System Are Associated with Clinical Outcomes of Patients with Crohn’s Disease

`R0089` · 2018 · IBD · data: CR · cited in paper: no  
Digestive Diseases and Sciences · [10.1007/s10620-018-5110-8](https://doi.org/10.1007/s10620-018-5110-8)

Study of disease-activity patterns recorded with a mobile monitoring system in Crohn disease and their association with clinical outcomes. No abstract was available in the database export, so this summary is limited to the title.

### 67. Disparity in Crohn’s disease activity between home and clinics is associated with unscheduled hospital visits due to disease flares

`R0090` · 2018 · IBD · data: SR · cited in paper: no  
Korean Journal of Internal Medicine · [10.3904/kjim.2016.387](https://doi.org/10.3904/kjim.2016.387)

Multicentre study of 143 Crohn disease patients reporting symptoms weekly in a web diary for at least three months. A third showed high activity at home but normal activity at the next clinic visit. This disparity independently raised the risk of unscheduled hospital visits for flares.

### 68. Novel Perceived Stress and Life Events Precede Flares of Inflammatory Bowel Disease: A Prospective 12-Month Follow-Up Study

`R0157` · 2019 · IBD · data: SR · cited in paper: no  
Journal of Crohn S and Colitis · [10.1093/ecco-jcc/jjy177](https://doi.org/10.1093/ecco-jcc/jjy177)

Prospective 12-month study of 417 IBD patients in the myIBDcoach telemedicine cohort reporting disease activity and psychosocial measures every one to three months. Forty-nine had a flare. Recent life events (OR 1.81) and newly reported perceived stress (OR 2.92) were associated with flares in the following three months; general stress was not.

### 69. Novel methods of incorporating time in longitudinal multivariate analysis reveals hidden associations with disease activity in systemic lupus erythematosus

`R0158` · 2019 · SLE · data: CR · cited in paper: no  
Frontiers in Immunology · [10.3389/fimmu.2019.01649](https://doi.org/10.3389/fimmu.2019.01649)

Proof-of-concept study in systemic lupus erythematosus using 843 visits from 110 patients with four serum biomarkers and 13 laboratory values. Clustering with dynamic time warping revealed patient subgroups whose biomarkers related more strongly to disease activity, and time-aware regression predicted activity better than time-agnostic models.

### 70. Spectrum of susceptibility to air quality and weather in individual children with atopic dermatitis

`R0167` · 2019 · AD · data: CR · cited in paper: no  
Pediatric Allergy and Immunology · [10.1111/pai.13005](https://doi.org/10.1111/pai.13005)

Followed 89 children with atopic dermatitis for an average of 257 days of daily symptom records. Individual responses to air pollutants and weather varied widely; overall, several pollutants worsened symptoms and 72% of children responded to at least one exposure. The authors argue for individualised forecasting models.

### 71. Development and feasibility of a telemonitoring tool with full integration in the electronic medical record: a proof of concept study for patients with inflammatory bowel disease in remission on biological therapy

`R0205` · 2020 · IBD · data: SR · cited in paper: no  
Scandinavian Journal of Gastroenterology · [10.1080/00365521.2020.1735506](https://doi.org/10.1080/00365521.2020.1735506)

Proof-of-concept of an IBD telemonitoring app fully integrated into the electronic medical record, for patients in remission on biologics. Over one year, 45 patients completed weekly and monthly questionnaires; nine generated activity alerts and one flare was confirmed by endoscopy. Median questionnaire compliance was 52%.

### 72. Pain and self-reported swollen joints are main drivers of patient-reported flares in rheumatoid arthritis: Results from a 12-month observational study

`R0229` · 2020 · RA · data: SR · cited in paper: no  
Journal of Rheumatology · [10.3899/jrheum.190760](https://doi.org/10.3899/jrheum.190760)

Twelve-month observational study of 80 rheumatoid arthritis patients in low disease activity who reported flares every three months. Eighty percent reported at least one flare, mostly short. Flare was independently associated with pain, patient-reported swollen joints and the evaluator's global assessment, and with treatment escalation.

### 73. IMPROVE 1.0: Individual Monitoring of Psoriasis Activity by Regular Online App Questionnaires and Outpatient Visits

`R0303` · 2021 · Psoriasis · data: SR · cited in paper: no  
Frontiers in Medicine · [10.3389/fmed.2021.648233](https://doi.org/10.3389/fmed.2021.648233)

IMPROVE 1.0 study of a psoriasis self-monitoring app over one year in 12 patients, with dermatologist checks every two months. App-reported severity and quality of life correlated closely with physician assessment, and in some patients worsening followed rises in stress, suggesting room for preventive use.

### 74. Understanding flare in axial spondyloarthritis: Novel insights from daily self-reported flare experience

`R0367` · 2021 · axSpA · data: SR · cited in paper: yes  
Rheumatology Advances in Practice · [10.1093/rap/rkab082](https://doi.org/10.1093/rap/rkab082)

Analyses daily self-reported flare experience in axial spondyloarthritis from the Project Nightingale app over two years. Of 189 participants, 143 recorded a flare; flares lasted 4.3 days on average and recurred about every 35 days. Clustering found two groups differing in flare intensity and duration but with similar clinical characteristics.

### 75. Correspondence between patient-reported flare and disease activity score variation in axial spondyloarthritis: A 12-months web-based study

`R0414` · 2022 · axSpA · data: SR · cited in paper: no  
Joint Bone Spine · [10.1016/j.jbspin.2022.105422](https://doi.org/10.1016/j.jbspin.2022.105422)

Twelve-month web-based study comparing patient-reported flares with changes in disease activity scores in axial spondyloarthritis. No abstract was available in the database export, so this summary is limited to the title.

### 76. Medication Interruptions and Subsequent Disease Flares During the COVID-19 Pandemic: A Longitudinal Online Study of Patients With Rheumatic Disease

`R0450` · 2022 · RA · data: SR · cited in paper: no  
Arthritis Care and Research · [10.1002/acr.24837](https://doi.org/10.1002/acr.24837)

Online longitudinal study of 2,424 patients with rheumatic diseases during the COVID-19 pandemic. Interruptions in disease-modifying drugs were associated with more severe flares at the next survey (OR 1.71), though not with any flare. Anxiety fell over time while drug interruptions first fell and then rose.

### 77. Monitoring chronic inflammatory musculoskeletal diseases mixing virtual and face-to-face assessments—Results of the digireuma study

`R0454` · 2022 · RA · data: SR · cited in paper: no  
Plos Digital Health · [10.1371/journal.pdig.0000157](https://doi.org/10.1371/journal.pdig.0000157)

Digireuma study of a hybrid virtual and face-to-face monitoring model for rheumatoid arthritis and spondyloarthritis using the Adhera app. Over three months, 46 patients produced over 7,000 interactions and 26 alerts, mostly flares, of which 69% were managed remotely. User satisfaction was high.

### 78. Monitoring of Disease Activity With a Smartphone App in Routine Clinical Care in Patients With Axial Spondyloarthritis

`R0455` · 2022 · axSpA · data: SR · cited in paper: no  
Journal of Rheumatology · [10.3899/jrheum.211116](https://doi.org/10.3899/jrheum.211116)

Six-month study of the AxSpA Live app in routine care of axial spondyloarthritis. Of 103 patients, 69 took part; adherence to two-weekly app exports was only about 29%. Digital and paper BASDAI scores agreed almost perfectly (ICC 0.99). Higher disease activity and older age predicted better adherence.

### 79. Quantifying Rheumatoid Arthritis Disease Activity Using a Multimodal Sensing Knee Brace

`R0479` · 2022 · RA · data: CR · cited in paper: no  
IEEE Transactions on Biomedical Engineering · [10.1109/tbme.2022.3177074](https://doi.org/10.1109/tbme.2022.3177074)

Measured joint acoustic emissions, electrical bioimpedance and kinematics with a custom sensing knee brace in 11 rheumatoid arthritis patients over three weeks. A linear discriminant model predicted DAS28-ESR level with an AUC of 0.82, and acoustic features alone classified ESR level with an AUC of 0.93. Most patients were willing to use the brace at home.

### 80. Self-reported flares among people living with inflammatory bowel disease are associated with stress and worry but not associated with recent diet changes: The Manitoba Living with IBD Study

`R0491` · 2022 · IBD · data: SR · cited in paper: no  
Journal of Parenteral and Enteral Nutrition · [10.1002/jpen.2349](https://doi.org/10.1002/jpen.2349)

Matched case-control analysis within the Manitoba Living with IBD Study: 95 flare and non-flare pairs from 128 adults followed biweekly for one year. Flares were linked to elevated faecal calprotectin, emotional difficulties and stress or worry, but not to recent changes in the foods assessed, although many patients believed food triggers flares.

### 81. Smartphone Pedometer Sensor Application for Evaluating Disease Activity and Predicting Comorbidities in Patients with Rheumatoid Arthritis: A Validation Study

`R0494` · 2022 · RA · data: W, SR · cited in paper: no  
Sensors · [10.3390/s22239396](https://doi.org/10.3390/s22239396)

Validated step counting by the built-in Android pedometer sensor in rheumatoid arthritis patients walking on a treadmill at six speeds. Overall mean absolute percentage error was 5.9%, rising to 18.5% at the slowest speed. Error was unrelated to clinical parameters, so the app is valid for step counting except at very slow walking.

### 82. The complex relationship between diet, symptoms, and intestinal inflammation in persons with inflammatory bowel disease: The Manitoba Living With IBD Study

`R0500` · 2022 · IBD · data: SR · cited in paper: no  
Journal of Parenteral and Enteral Nutrition · [10.1002/jpen.2257](https://doi.org/10.1002/jpen.2257)

Examined diet quality and IBD activity in 153 Manitoba Living with IBD participants with food questionnaires at baseline and one year. A moderate healthy-diet score was linked to lower odds of raised faecal calprotectin but higher odds of a self-reported flare, suggesting symptoms and inflammation respond differently to diet.

### 83. Using patient-reported data from a smartphone app to capture and characterize real-Time patient-reported flares in rheumatoid arthritis

`R0512` · 2022 · RA · data: SR · cited in paper: yes  
Rheumatology Advances in Practice · [10.1093/rap/rkac021](https://doi.org/10.1093/rap/rkac021)

Used the Remote Monitoring of RA app study: 20 patients tracked daily symptoms and weekly flares for about 81 days. Fifty-four of 198 weeks were flare weeks. Higher mean and rising symptom scores in the preceding week raised flare odds; for pain, mean (OR 1.83) and variability (OR 3.12) were associated with flare.

### 84. Association of digital measures and self-reported fatigue: a remote observational study in healthy participants and participants with chronic inflammatory rheumatic disease

`R0545` · 2023 · SLE · data: W, SR · cited in paper: no  
Frontiers in Digital Health · [10.3389/fdgth.2023.1099456](https://doi.org/10.3389/fdgth.2023.1099456)

One-month remote study of 296 US participants, including people with Sjogren syndrome and lupus, combining Fitbit heart rate, activity and sleep with app questions. Clustering identified sleep-affected, fatigued and healthy digital phenotypes, and gradient-boosting classifiers predicted reported fatigue, with pain, mood, resting heart rate and steps as key features.

### 85. High Perceived Stress is Associated With Increased Risk of Ulcerative Colitis Clinical Flares

`R0568` · 2023 · IBD · data: SR · cited in paper: no  
Clinical Gastroenterology and Hepatology · [10.1016/j.cgh.2022.07.025](https://doi.org/10.1016/j.cgh.2022.07.025)

Followed 110 ulcerative colitis patients in remission for a mean of 66 weeks with two-weekly symptom reports and baseline stress and autonomic testing. High perceived stress gave 3.6 times higher odds of a clinical flare but not of a biochemical flare, and was associated with greater baseline electrodermal activity.

### 86. Patient-centric assessment of rheumatoid arthritis using a smartwatch and bespoke mobile app in a clinical setting

`R0593` · 2023 · RA · data: W, SR · cited in paper: no  
Scientific Reports · [10.1038/s41598-023-45387-7](https://doi.org/10.1038/s41598-023-45387-7)

Fourteen-day study of continuous monitoring with an iPhone app and Apple Watch in 28 rheumatoid arthritis patients and matched controls. Completion exceeded 97%. Guided tests such as lie-to-stand time separated patients from controls, and patients reporting more stiffness, pain and fatigue performed worse on movement tests.

### 87. Perceived Stress and Prediction of Worse Disease Activity and Symptoms in a Multiracial, Multiethnic Systemic Lupus Erythematosus Cohort

`R0595` · 2023 · SLE · data: SR · cited in paper: no  
Arthritis Care and Research · [10.1002/acr.25076](https://doi.org/10.1002/acr.25076)

Used the California Lupus Epidemiology Study (260 participants) with annual Perceived Stress Scale scores. Over three years, a rise in stress was independently associated with higher physician-assessed and self-reported disease activity, more pain and more fatigue at follow-up.

### 88. Tracking of Systemic Lupus Erythematosus (SLE) Longitudinally Using Biosensor and Patient-Reported Data: A Report on the Fully Decentralized Mobile Study to Measure and Predict Lupus Disease Activity Using Digital Signals—The OASIS Study

`R0619` · 2023 · SLE · data: W, SR · cited in paper: yes  
Biotech · [10.3390/biotech12040062](https://doi.org/10.3390/biotech12040062)

OASIS, a fully decentralised mobile study of systemic lupus erythematosus recruited online. Of 550 participants completing surveys, 144 wore smartwatches and medical records were obtained for 68. Feature selection gave a 26-feature model classifying record-based flare risk and a 25-feature Bayesian model predicting participant-reported possible flares over time.

### 89. A Pilot Study Using a Smartwatch to Search for Biomarkers of Heart Rate Variability in Active Ulcerative Colitis

`R0628` · 2024 · IBD · data: W, SR · cited in paper: yes  
Inflammatory Intestinal Diseases · [10.1159/000543295](https://doi.org/10.1159/000543295)

Pilot study of nine patients with active ulcerative colitis wearing a Fitbit for three months while entering daily SCCAI scores. Night-time heart rate variability measures (RMSSD, HF, LF) were weakly inversely correlated with symptom scores, suggesting parasympathetic indices as candidate digital biomarkers.

### 90. Agreement between patient-reported flares and clinically significant flare status in patients with rheumatoid arthritis in sustained remission: data from the ARCTIC REWIND trials

`R0641` · 2024 · RA · data: SR · cited in paper: yes  
Rmd Open · [10.1136/rmdopen-2024-004444](https://doi.org/10.1136/rmdopen-2024-004444)

Pooled 12-month data from the ARCTIC REWIND tapering trials: 248 rheumatoid arthritis patients in sustained remission. Patient-reported and clinically significant flare status agreed at 91% of visits, with 91% sensitivity and specificity; negative predictive value was 99% and positive predictive value 46%, so self-report reliably rules out flare.

### 91. Digital health technologies and machine learning augment patient reported outcomes to remotely characterise rheumatoid arthritis

`R0692` · 2024 · RA · data: W, SR · cited in paper: yes  
Npj Digital Medicine · [10.1038/s41746-024-01013-y](https://doi.org/10.1038/s41746-024-01013-y)

weaRAble-PRO, a 14-day study of 30 rheumatoid arthritis patients and 30 healthy controls using iPhone guided tests and Apple Watch sensing. A machine-learning framework separated patients from controls (F1 0.807), and adding sensor features to patient-reported outcomes improved severity classification (F1 0.833 vs 0.759).

### 92. Examining the role of patient-reported external factors and risk of relapse in anti-neutrophilic cytoplasmic autoantibody vasculitis

`R0700` · 2024 · Vasculitis · data: SR · cited in paper: yes  
Frontiers in Nephrology · [10.3389/fneph.2024.1404451](https://doi.org/10.3389/fneph.2024.1404451)

Analysed surveys collected every three to six months from 2011 to 2022 in an ANCA vasculitis cohort, comparing patients who relapsed with those in remission over 15 months. Stress and insect bites did not differ, but relapsing patients reported more upper respiratory and other infections, especially 9 to 15 months before relapse.

### 93. Patient-Reported Sinonasal Symptoms and Risk of Relapse in Antineutrophil Cytoplasmic Antibody–Associated Vasculitis

`R0743` · 2024 · Vasculitis · data: SR · cited in paper: yes  
Arthritis Care and Research · [10.1002/acr.25329](https://doi.org/10.1002/acr.25329)

Prospective study of 168 patients with ANCA-associated vasculitis and 51 controls over 773 visits using the SNOT-22 sinonasal questionnaire. Scores were higher in active disease and rose months to years before relapse; higher scores were associated with increased relapse risk (hazard ratio 2.7).

### 94. Wearable activity tracker study exploring rheumatoid arthritis patients’ disease activity using patient-reported outcome measures, clinical measures, and biometric sensor data (the wear study)

`R0793` · 2024 · RA · data: W, SR · cited in paper: yes  
Contemporary Clinical Trials Communications · [10.1016/j.conctc.2024.101272](https://doi.org/10.1016/j.conctc.2024.101272)

Protocol of the WEAR study in rheumatoid arthritis patients starting upadacitinib or adalimumab in community practices. Over three to six months it will combine physician data, daily and weekly app-based patient-reported outcomes and wearable sensor data to relate them to treatment response. No results yet.

### 95. Continuous Monitoring of CRP, IL-6, and Calprotectin in Inflammatory Bowel Disease Using a Perspiration-Based Wearable Device

`R0875` · 2025 · IBD · data: W · cited in paper: yes  
Inflammatory Bowel Diseases · [10.1093/ibd/izae054](https://doi.org/10.1093/ibd/izae054)

Tested a perspiration-based wearable sensor measuring CRP, IL-6 and calprotectin in 33 people with IBD over 40 to 130 minutes. Sweat calprotectin was higher in active than in remission disease, and sweat markers correlated moderately to strongly with serum levels (R2 0.54 to 0.72).

### 96. Development of a questionnaire for the detection of flares in atopic dermatitis treated with biologics and small molecules: a pilot study

`R0884` · 2025 · AD · data: SR · cited in paper: yes  
Italian Journal of Dermatology and Venereology · [10.23736/s2784-8671.25.08034-x](https://doi.org/10.23736/s2784-8671.25.08034-x)

Pilot of a daily questionnaire on itch and topical steroid use to detect flares in atopic dermatitis during the first month of systemic treatment. Of 47 patients, 13 reported at least one flare; flares occurred in 38% on dupilumab, 17% on tralokinumab and none on upadacitinib. The tool is not yet validated.

### 97. Identifying axial spondyloarthritis flares using the Evaluation of Ankylosing Spondylitis Quality of Life (EASiQoL) patient-reported outcome measure via an online portal: the FASTER study protocol

`R0938` · 2025 · axSpA · data: SR · cited in paper: yes  
Rheumatology Advances in Practice · [10.1093/rap/rkaf107](https://doi.org/10.1093/rap/rkaf107)

Protocol of the FASTER study, a 12-month mixed-methods cohort testing whether monthly online completion of the EASiQoL quality-of-life measure can identify flares in axial spondyloarthritis. Up to about 1,280 respondents are expected, with interviews of up to 40 who report a flare.

### 98. Patient-reported outcomes as early warning signs of flare following drug cessation in rheumatoid arthritis

`R0979` · 2025 · RA · data: SR · cited in paper: yes  
Rmd Open · [10.1136/rmdopen-2025-005442](https://doi.org/10.1136/rmdopen-2025-005442)

BIO-FLARE cohort of 121 rheumatoid arthritis patients in sustained remission after stopping conventional DMARDs, followed for six months; 58 flared. Worsening in each of four patient-reported measures was strongly associated with flare, and the RA Flare Questionnaire and FLARE-RA discriminated flare with an AUC of 0.90.

### 99. Perceived Stress and Prediction of Worse Patient-Reported Outcomes in a Rheumatoid Arthritis Cohort

`R0981` · 2025 · RA · data: SR · cited in paper: yes  
Arthritis Care and Research · [10.1002/acr.25543](https://doi.org/10.1002/acr.25543)

Longitudinal cohort of 133 rheumatoid arthritis patients assessed every six months for 18 months. Greater perceived stress predicted higher self-reported disease activity, more pain and fatigue, and lower physical function at the next visit; the effects were clinically meaningful except for disease activity.

### 100. Associations Between Smartphone-Derived Behavioral Data and Rheumatoid Arthritis Flares

`R1134` · 2026 · RA · data: W, SR · cited in paper: yes  
Acr Open Rheumatology · [10.1002/acr2.70162](https://doi.org/10.1002/acr2.70162)

Study of 292 FORWARD Databank adults with rheumatoid arthritis combining patient-reported outcomes with passive smartphone mobility and communication data. Most reported flares. Lower mobility radius, slower reaction times and shorter texts were associated with flares, as were worse patient global assessment and pain; flares were less common in summer.

### 101. Exploring the feasibility of modeling next-day fatigue and sleepiness using digital sleep tracker data in neurodegenerative and immune-mediated inflammatory diseases

`R1207` · 2026 · Other · data: W, SR · cited in paper: yes  
Frontiers in Digital Health · [10.3389/fdgth.2026.1752629](https://doi.org/10.3389/fdgth.2026.1752629)

IDEA-FAST feasibility study of 134 participants (healthy, neurodegenerative and immune-mediated disease) wearing three sleep trackers over 3,062 nights. Machine-learning models predicted next-day physical fatigue in healthy adults with an AUC of 0.75, but performance in disease groups was modest (around 0.62 to 0.66).

### 102. Longitudinal fatigue outcomes and prediction in inflammatory arthritis: a real-world digital cohort study

`R1259` · 2026 · RA · data: CR · cited in paper: yes  
Rheumatology International · [10.1007/s00296-026-06308-9](https://doi.org/10.1007/s00296-026-06308-9)

Real-world digital cohort of 2,660 inflammatory arthritis patients with Brief Fatigue Inventory data from the Midaia app. Fatigue trajectories were heterogeneous and barely changed after adjusting for loss to follow-up. Baseline fatigue dominated prediction; machine-learning discrimination was modest (AUC 0.651 to 0.720).

### 103. Psychological distress predicts disease activity in inflammatory bowel disease: Results from the mind-body IBD longitudinal study

`R1315` · 2026 · IBD · data: W, SR · cited in paper: yes  
Brain Behavior and Immunity Health · [10.1016/j.bbih.2025.101147](https://doi.org/10.1016/j.bbih.2025.101147)

Mind-body IBD study of 157 patients reporting distress, behaviours and symptoms at three six-monthly waves, with faecal calprotectin. Baseline distress predicted higher self-reported disease activity six months later but not calprotectin, with poor sleep mediating about half of the effect; distress also predicted healthcare use and flares.

### 104. Real-World Study to Evaluate Change in Clinical, Wearable Biosensor and Patient-Reported Outcomes Among Patients With Rheumatoid Arthritis Initiating Treatment With a JAK or Tumor Necrosis Factor Inhibitor

`R1320` · 2026 · RA · data: W, SR · cited in paper: yes  
Arthritis Care and Research · [10.1002/acr.80124](https://doi.org/10.1002/acr.80124)

Real-world study of rheumatoid arthritis patients starting upadacitinib or adalimumab in 28 US community clinics, with app-based PROMIS measures and Fitbit activity. Of 299 recruited, 150 provided clinical and patient-reported data and 95 biosensor data. Disease activity and symptoms improved, and changes in patient-reported outcomes explained 52% of change in CDAI.

### 105. Smartwatch-Derived Nocturnal Scratching Metrics Capture Disease Activity and Severity in Pediatric Atopic Dermatitis

`R1349` · 2026 · AD · data: W, SR · cited in paper: yes  
Journal of Clinical Medicine · [10.3390/jcm15093380](https://doi.org/10.3390/jcm15093380)

Prospective study of 50 children with atopic dermatitis wearing an Apple Watch with an itch-tracking app for 5 to 14 nights. Nocturnal scratching metrics correlated with eczema severity and serum TARC, fell with clinical improvement, and a scratch-burden model identified meaningful improvement with an AUC of 0.78.

### 106. Wearable Devices Identify Altered Sleep Characteristics and Sleep Trajectories in Active Inflammatory Bowel Disease

`R1389` · 2026 · IBD · data: W · cited in paper: yes  
Clinical Gastroenterology and Hepatology · [10.1016/j.cgh.2025.06.003](https://doi.org/10.1016/j.cgh.2025.06.003)

Study using wearable devices to describe sleep characteristics and sleep trajectories in active inflammatory bowel disease. No abstract was available in the database export, so this summary is limited to the title.

### 107. Wearable devices detect physiological changes that precede and are associated with symptomatic and inflammatory rheumatoid arthritis flares

`R1392` · 2026 · RA · data: W, SR · cited in paper: yes  
Scientific Reports · [10.1038/s41598-025-29748-y](https://doi.org/10.1038/s41598-025-29748-y)

Followed 53 rheumatoid arthritis patients wearing an Apple Watch, Fitbit or Oura Ring for about 105 days each, with daily surveys and inflammation tests. Heart rate, resting heart rate and steps differed between flare and remission periods, circadian heart-rate-variability features separated flares from remission, and all metrics changed up to four weeks before a flare.

## Data-acquisition studies (16)

### 108. Harnessing person-generated health data to accelerate patient-centered outcomes research: The Crohn's and Colitis Foundation of America PCORnet Patient Powered Research Network (CCFA Partners)

`R0019` · 2016 · IBD · data: W · cited in paper: no  
Journal of the American Medical Informatics Association · [10.1093/jamia/ocv191](https://doi.org/10.1093/jamia/ocv191)

Describes CCFA Partners, a patient-powered research network for inflammatory bowel disease within PCORnet. It provides infrastructure, patient governance and a portal for sharing person-generated health data, recruiting members and contacting them for studies. No outcome data are reported; the contribution is the research infrastructure.

### 109. Cloudy with a chance of pain: Engagement and subsequent attrition of daily data entry in a smartphone pilot study tracking weather, disease severity, and physical activity in patients with rheumatoid arthritis

`R0042` · 2017 · RA · data: W, SR · cited in paper: no  
Jmir Mhealth and Uhealth · [10.2196/mhealth.6496](https://doi.org/10.2196/mhealth.6496)

Pilot of a co-designed smartphone app linking weather to joint pain in rheumatoid arthritis. Twenty patients entered daily symptoms for 60 days, with GPS and accelerometer capture. Six withdrew; mean completion of daily entries was 68%. Engagement was helped by a simple interface, reminders and data visualisation, and limited mainly by battery drain from the sensing app.

### 110. Living with Inflammatory Bowel Disease: Protocol for a Longitudinal Study of Factors Associated with Symptom Exacerbations

`R0101` · 2018 · IBD · data: SR · cited in paper: yes  
Jmir Research Protocols · [10.2196/11317](https://doi.org/10.2196/11317)

Protocol and cohort description of a one-year web-based study of factors behind symptom exacerbation in IBD. Adults completed surveys every two weeks and gave stool samples for faecal calprotectin. Of 155 enrolled, 153 completed the study and 74 had at least one symptom exacerbation; risk-factor analyses were still pending.

### 111. Digital tracking of rheumatoid arthritis longitudinally (digital) using biosensor and patient-reported outcome data: Protocol for a real-world study

`R0145` · 2019 · RA · data: W, SR · cited in paper: yes  
Jmir Research Protocols · [10.2196/14665](https://doi.org/10.2196/14665)

Protocol of the DIGITAL study in rheumatoid arthritis, planning to give 250 ArthritisPower registry members a consumer smartwatch for six months. Daily and weekly electronic patient-reported outcomes are collected by app. The study aims to relate activity, heart rate and sleep to pain, fatigue, function and flare, and to study adherence; no results yet.

### 112. Determinants of Longitudinal Adherence in Smartphone-Based Self-Tracking for Chronic Health Conditions: Evidence from Axial Spondyloarthritis

`R0289` · 2021 · axSpA · data: W, SR · cited in paper: yes  
Proceedings of the ACM on Interactive Mobile Wearable and Ubiquitous Technologies · [10.1145/3448093](https://doi.org/10.1145/3448093)

Analyses adherence to smartphone self-tracking in axial spondyloarthritis using two studies: 184 patients using the uMotif app for up to 593 days and a survey of 108 patients. Six correlates of adherence were found, including age, device type, preferred data types, timing of app use and reported symptom severity.

### 113. Patient adherence with a smartphone app for patient-reported outcomes in rheumatoid arthritis

`R0329` · 2021 · RA · data: SR · cited in paper: no  
Rheumatology United Kingdom · [10.1093/rheumatology/keaa202](https://doi.org/10.1093/rheumatology/keaa202)

Reports six-month adherence to a daily patient-reported outcome app for rheumatoid arthritis, tested within a randomised trial. Among 78 patients given the app, median adherence to daily questions was 79%. Age of 65 or older and lower baseline disease activity predicted higher adherence.

### 114. Participant Engagement and Adherence to Providing Smartwatch and Patient-Reported Outcome Data: Digital Tracking of Rheumatoid Arthritis Longitudinally (DIGITAL) Real-World Study

`R0592` · 2023 · RA · data: W, SR · cited in paper: no  
Jmir Human Factors · [10.2196/44034](https://doi.org/10.2196/44034)

Reports engagement in the DIGITAL rheumatoid arthritis study, which used a 14-day run-in before an 84-day app and smartwatch period. Of 470 interested people, 278 completed the run-in. Adherence was 87% for weekly reports, 57% for daily reports and 82% for smartwatch data; 53% met all criteria. A run-in and prompts appear to help engagement.

### 115. COTIDIANA Dataset - Smartphone-Collected Data on the Mobility, Finger Dexterity, and Mental Health of People With Rheumatic and Musculoskeletal Diseases

`R0662` · 2024 · Other · data: W, SR · cited in paper: yes  
IEEE Journal of Biomedical and Health Informatics · [10.1109/jbhi.2024.3456069](https://doi.org/10.1109/jbhi.2024.3456069)

Introduces COTIDIANA, an open multimodal dataset of smartphone sensing in rheumatic and musculoskeletal diseases. It covers mobility, finger dexterity (keyboard metrics) and mental health, from 31 patients and 28 matched controls with reference scales. A preliminary analysis suggests the metrics can predict diagnosis and condition characteristics.

### 116. Evaluation of the adherence of patients with chronic inflammatory bowel diseases to a PRO telemonitoring using connected devices: a prospective monocentric study

`R0697` · 2024 · IBD · data: SR · cited in paper: yes  
Acta Gastro Enterologica Belgica · [10.51821/87.4.13449](https://doi.org/10.51821/87.4.13449)

Prospective single-centre study of adherence to connected-device telemonitoring of patient-reported outcomes in IBD over nine months. Only 31% of patients recorded at least half of the planned entries, and overall adherence was about 40%. Technical difficulties were the main barrier; patients and clinicians still rated the approach relevant.

### 117. Feasibility of Long-Term Physical Activity Measurement With a Wearable Activity Tracker in Patients With Axial Spondyloarthritis: 1-Year Longitudinal Observational Study

`R0916` · 2025 · axSpA · data: W · cited in paper: yes  
Jmir Human Factors · [10.2196/68645](https://doi.org/10.2196/68645)

Analyses one year of wrist-tracker use (steps and heart rate) by patients with axial spondyloarthritis in low disease activity. Of 160 screened, 75 agreed and 64 were analysed. Median wear adherence was 66%, with 30% of step data missing. Clustering found adherent, minimal-use and intermittent groups; only about half were highly adherent.

### 118. Adherence to Psoriasis Remote Monitoring and Its Associations With Demographic, Clinical, and Health Care Use Characteristics: Multicenter Observational Study

`R1091` · 2026 · Psoriasis · data: SR · cited in paper: yes  
Jmir Formative Research · [10.2196/89706](https://doi.org/10.2196/89706)

Multicentre observational study of 12-month adherence to electronic patient-reported outcome monitoring in psoriasis across primary and specialised care in Estonia, linked to national insurance data. Among 102 patients, mean adherence was 63%. Older age was the only factor associated with higher adherence.

### 119. Characterizing Adherence to a Mobile Health App for Patient-Reported Outcomes in Rheumatoid Arthritis

`R1148` · 2026 · RA · data: SR · cited in paper: yes  
Rheumatology and Therapy · [10.1007/s40744-026-00843-4](https://doi.org/10.1007/s40744-026-00843-4)

Post hoc analysis of a 12-month trial of a patient-reported outcome app in rheumatoid arthritis with 149 participants. Adherence ranged from 44% to 77% depending on how it was defined, and app use stopped after about 150 days on average. Older age and more physician engagement with the data were linked to better adherence.

### 120. Daily Living Activity Dataset of Juvenile Rheumatic Patients From Wearables Data

`R1170` · 2026 · Other · data: W · cited in paper: yes  
IEEE Journal of Biomedical and Health Informatics · [10.1109/jbhi.2025.3597126](https://doi.org/10.1109/jbhi.2025.3597126)

Presents an open dataset of wrist and ankle accelerometer recordings of daily-living activities from children aged 2 to 18 with chronic rheumatic diseases and healthy controls, collected with a paediatric rheumatology centre. It is intended for developing machine-learning methods to assess severity and monitor disease remotely.

### 121. Digital physical-activity engagement and 12-week patient-reported outcomes in inflammatory arthritis: a retrospective real-world cohort study

`R1182` · 2026 · Other · data: SR · cited in paper: yes  
Clinical Rheumatology · [10.1007/s10067-026-08126-7](https://doi.org/10.1007/s10067-026-08126-7)

Retrospective real-world cohort study relating engagement with a digital physical-activity programme to patient-reported outcomes at 12 weeks in inflammatory arthritis. No abstract was available in the database export, so this summary is limited to the title.

### 122. Digital self-management engagement and long-term patient-reported outcome trajectories in inflammatory arthritis: a real-world retrospective cohort study

`R1183` · 2026 · Other · data: W, SR · cited in paper: yes  
Clinical Rheumatology · [10.1007/s10067-026-08425-z](https://doi.org/10.1007/s10067-026-08425-z)

Retrospective cohort of 3,513 adults with inflammatory arthritis using a certified self-management app. Patients completing three or more self-management plans had more favourable long-term trajectories of patient global assessment, pain and RAPID3 than non-users. The authors treat this as an engagement-associated pattern, not a causal effect.

### 123. Implementation and real-world feasibility of a digital psoriasis self-management app: a 12-month prospective observational study

`R1238` · 2026 · Psoriasis · data: SR · cited in paper: yes  
Frontiers in Digital Health · [10.3389/fdgth.2026.1859965](https://doi.org/10.3389/fdgth.2026.1859965)

Twelve-month single-arm feasibility study of a psoriasis self-management app in two German dermatology clinics with 182 participants. Activation was 70% and 12-month retention 58%. Severity and quality-of-life scores fell over time, but the uncontrolled design and lack of a dose-response relation mean the change cannot be attributed to the app.
