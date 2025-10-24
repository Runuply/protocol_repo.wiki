# Workshop Overview

**Event:** 10x Genomics Visium HD Spatial Gene Expression Data Analysis Workshop  
**Date:** Thursday, October 23, 2025 (9 AM – 4 PM)  
**Location:** MedSci II, Furstenberg Room 2710  
**Instructor:** Divya Kumar (Staff Scientist, Applied Bioinformatics, 10x Genomics)

---

Please complete this short list of tasks before the event to ensure a smooth experience on the day of the workshop.

1. **Bring a laptop** (Windows or MacOS) to the event to participate.  
2. **Sign up for a 10X Cloud Analysis account:** [sign up or sign in](https://www.10xgenomics.com/products/cloud-analysis)  
   *(Please reply All with the email you used to sign up so we can transfer a project to you for the workshop.)*
3. **Download and install the latest [Loupe Browser](https://www.10xgenomics.com/products/loupe-browser/downloads).**
4. **Download the workshop data bundle (~8 GB):** [visium_hd_workshop_v1.4.zip](https://cf.10xgenomics.com/supp/spatial-exp/analysis-workshop/visium_hd_workshop_v1.4.zip)
5. **Have a Google account** and be able to open [Colab](https://colab.research.google.com/).  
   Optional: upgrade to **Colab Pro** (free for students and educators).
6. **Fill out the [pre-workshop survey](https://10xgenomics.co1.qualtrics.com/jfe/form/SV_e8O8eeI9SG3gQ98).**
7. View the [agenda](https://www.10xgenomics.com/analysis-guides/workshop-visium-hd-analysis).  

---

## 🤫 Key Technical Notes

### Visium HD Technology
- Automated barcoding on an HD slide (6.5 mm area, 8 × 8 mm fiducial frame)  
- Each slide has **2 × 2 µm barcoded squares**, often binned to 8 × 8 µm to improve signal  
- Oocytes (~70–80 µm diameter) may span multiple bins  
- **Read 1:** UMI + Barcode  
- **Read 2:** Probe sequence (LHS/RHS) + Transcript (HD 3′ probe)

---

## ⚙️ Data Processing with Space Ranger

**Cell Segmentation Workflow**
1. Nuclei detection from background  
2. Barcode grouping around each nucleus to assign Cell IDs  

Each nucleus defines a “cell bin” (2 µm, 8 µm, 16 µm, or custom).

---
## Analysis Framework with 10x Tools 

Navigate to https://cloud.10xgenomics.com/ (10x Genomics Cloud). The basic tier is free if you don't need to store data indefinitely; note that uploaded and analyzed data are retained only for a limited time. On the home page click Go to Cloud Analysis, then select Create New Project. Running the analysis can take some time, so ensure your FASTQ files and image files are ready. The image should include the H&E staining and the region of interest marked with dotted lines for Visium HD. The output will include a .cloupe file, which you can open with Loupe Browser (v9.0.0). 

2.1. When identifying clusters, you can start with K‑means clustering. We chose 7 clusters; graph‑based clustering may yield more clusters but their biological identity may be uncertain. 

2.2. In the Features section, upload your marker list (in CSV format) or manually input markers. For example, here is the marker list we used:

### Marker List

| Name    | List         |
|----------|--------------|
| CEACAM6 | Tumor        |
| NKD1    | Tumor        |
| KRT23   | Tumor        |
| ECGBP   | Goblet Cells |

---

## 📘 Further Reading
- [10x Genomics Analysis Guides](https://www.10xgenomics.com/analysis-guides)

## More info
[tutorial-visium-hd-multi-sample-python-colab](https://www.10xgenomics.com/analysis-guides/tutorial-visium-hd-multi-sample-python-colab)

[Visium_HD_multi_sample_comparison_python.ipynb](https://colab.research.google.com/github/10XGenomics/analysis_guides/blob/main/Visium_HD_multi_sample_comparison_python.ipynb#scrollTo=jAuMkRHT04U4)

[Compare the HD probe and 3’ solutions](https://www.10xgenomics.com/platforms/visium/product-family?utm_medium=search&utm_source=google&utm_term=visium+hd+3%27&useroffertype=website-page&utm_content=website-page&utm_campaign=701KW00000197t4YAA&usercampaignid=701KW00000197t4YAA&gad_source=1)

[example of space ranger](https://cf.10xgenomics.com/samples/spatial-exp/4.0.1/Visium_HD_Human_Colon_Cancer/Visium_HD_Human_Colon_Cancer_web_summary.html)

[workshop data set from 10x](https://www.10xgenomics.com/datasets/visium-hd-cytassist-gene-expression-libraries-of-human-crc-v4)

[GSEA_of_the_colorectal_tumor_microenvironment.ipynb](https://colab.research.google.com/github/10XGenomics/analysis_guides/blob/main/GSEA_of_the_colorectal_tumor_microenvironment.ipynb#scrollTo=qwHysLNacT0b)