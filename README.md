# Deep Learning based ARS image analysis of Microfluidic Droplets

**Research Group:** Applied Systems Biology  
**Contributions:** Arjun Sarkar, Carl-Magnus Svensson  
**Head:** Prof. Dr. Marc Thilo Figge  
**Department:** Applied Systems Biology  
**Institute:** Leibniz Institute for Natural Product Research and Infection Biology (Hans Knöll Institute, HKI)  
**Address:**  
Adolf-Reichwein-Straße 23  
07745 Jena, Germany  
**Website:** [Applied Systems Biology](https://asb.hki-jena.de/)

---

Link to Paper - https://www.sciencedirect.com/science/article/pii/S092540052401596X?via%3Dihub 

## Background

This repository provides the code to process angle-resolved scattering (ARS) images of microfluidic droplets for rapid, label-free detection of bacterial growth and antibiotic susceptibility. A convolutional neural network analyzes ARS images captured over time to predict microbial growth in picoliter droplets, enabling phenotypic antibiotic susceptibility testing within 1–2 hours.

---

## Repository Overview

1. **OD Unsupervised Clustering**  
   Notebooks to extract features from ARS images at different exposure times (800 µs, 1500 µs) and apply PCA or clustering to separate droplets by optical density—validating that early growth states form distinct clusters.

2. **Falsely Triggered Image Removal**  
   Data-augmentation and CNN-based pipelines to detect and filter out “false trigger” images (frames without valid droplets), ensuring only bona fide droplet images are used downstream.

3. **S_aureus_E_coli_Classifier**  
   A single notebook training a CNN to distinguish ARS images of _S. aureus_ versus _E. coli_ droplets, demonstrating species-specific scattering patterns.

4. **Growth Analysis**  
   - **Augmentation**: Preprocess and augment datasets (OD 0, _E. coli_, _S. aureus_).  
   - **Regression**: Train models to predict growth metrics (e.g., optical density) from ARS images.  
   - **Time-Series Analysis**: Visualize and compare growth curves across experimental sets for both species.

5. **TET Analysis**  
   Experiments assessing _S. aureus_ growth under tetracycline (0.6, 2, 10 µg/mL) across replicates.  
   - **TET_*_set_* notebooks** generate droplet-level predictions.  
   - **Analysis_*_set_* notebooks** compile results into dose-response comparisons.  
   - **Check images** utility to visually inspect edge cases.

6. **Data Analysis**  
   - **ARS vs Brightfield**: Compare detection times between ARS imaging and traditional brightfield.  
   - **All Experiments Combined**: Normalize and aggregate results across _S. aureus_ and _E. coli_ runs.  
   - **Dilution Series & Statistical Plots**: Generate final figures (violin plots, significance tests) summarizing platform performance.

---

## Statistical Analysis

Contains R Markdown scripts for rigorous hypothesis testing and visualization:

- `ARS_vs_t_0.Rmd` & `ARS_vs_t_0_Ecoli.Rmd` – Significance of ARS signal over baseline (time 0) for each species.  
- `BF_vs_t_0.Rmd` – Equivalent analysis for brightfield imaging.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Citation

Graf, M., Sarkar, A., Svensson, C.-M., Munser, A.-S., Schröder, S., Hengoju, S., Rosenbaum, M. A., & Figge, M. T. (2025). Rapid detection of microbial antibiotic susceptibility via deep learning supported analysis of angle-resolved scattered-light images of picoliter droplet cultivations. *Sensors and Actuators B: Chemical, 424*, Article 136866. 
doi: 10.1016/j.snb.2024.136866  
