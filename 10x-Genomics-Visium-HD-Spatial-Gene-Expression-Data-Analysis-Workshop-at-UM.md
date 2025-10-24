<p>🗭 Workshop Overview<br/>Event: 10x Genomics Visium HD Spatial Gene Expression Data Analysis Workshop<br/>Date: Thursday, October 23, 2025 (9 AM – 4 PM)<br/>Location: MedSci II, Furstenberg Room 2710<br/>Instructor: Divya Kumar (Staff Scientist, Applied Bioinformatics, 10x Genomics)</p><p>Please complete this short list of tasks before the event to ensure a smooth experience on the day of the workshop.</p><ol><li>Plan to bring a laptop (Windows or MacOS) to the event to participate</li><li>Sign up for a 10X Cloud Analysis account: <a href="https://www.10xgenomics.com/products/cloud-analysis">sign up or sign in</a> (please reply All with the email you used to sign up so we can transfer a project to you for the workshop)</li><li>Download and install the latest <a href="https://www.10xgenomics.com/products/loupe-browser/downloads">Loupe Browser</a></li><li>Download the workshop data bundle (~8 GB): <a href="https://cf.10xgenomics.com/supp/spatial-exp/analysis-workshop/visium_hd_workshop_v1.4.zip">visium_hd_workshop_v1.4.zip</a></li><li>Have a google account and be able to open <a href="https://colab.research.google.com/">Colab</a>. Optional but recommended: upgrade to Colab Pro (no cost for students and educators).</li><li>Fill out the pre-workshop survey: <a href="https://10xgenomics.co1.qualtrics.com/jfe/form/SV_e8O8eeI9SG3gQ98">pre-workshop survey</a><br/>Here is the <a href="https://www.10xgenomics.com/analysis-guides/workshop-visium-hd-analysis">agenda</a> for the workshop. We are looking forward to seeing you at the workshop!</li></ol><p>Kind regards,<br/>Divya</p><p>🤫 Key Technical Notes</p><ol><li>Visium HD Technology<br/>Uses automated barcoding on an HD slide (6.5 mm area, 8 × 8 mm fiducial frame).<br/>Each slide has 2 × 2 µm barcoded squares, often binned to 8 × 8 µm to improve signal.<br/>Oocytes (~70–80 µm diameter) may span multiple bins.<br/>Read 1: UMI + Barcode<br/>Read 2: Probe sequence (LHS/RHS) + transcript (HD 3’ probe).</li><li>Input Images for Space Ranger<br/>CytAssist image → alignment reference<br/>Brightfield H&amp;E image → morphology<br/>Visium HD image → sequencing barcode capture</li></ol><p>⚙️ Data Processing with Space Ranger<br/>Cell Segmentation Workflow<br/>Two-step process:<br/>Nuclei detection from background.<br/>Barcode grouping around each nucleus to assign Cell IDs.</p><p>Each nucleus defines a “cell bin,” with available bin sizes (2 µm, 8 µm, 16 µm, or custom).<br/>Segmentation uses high-resolution microscope images.</p><ul><li>Running Space Ranger</li></ul><p>Option 1: 10x Cloud Analysis — <a href="https://cloud.10xgenomics.com/cloud-analysis">cloud.10xgenomics.com/cloud-analysis</a></p><p>Option 2: Local Linux system<br/>For large files, use the command-line uploader.</p><ul><li>🧹 Downstream &amp; Community Tools</li></ul><p>Quality Control<br/>Manual alignment check.<br/>Explore community-developed tools for further analysis.</p><ul><li>Tool Selection Tips</li></ul><p>Check literature citations.<br/>Review GitHub activity and issue tracking.</p><ul><li>Analysis Framework with 10x Tools</li></ul><ol><li>Navigate to https://cloud.10xgenomics.com (10x Genomics Cloud). The basic tier is free if you don’t need to store data indefinitely; note that uploaded and analyzed data are retained only for a limited time. On the home page click <strong>Go to Cloud Analysis</strong>, then select <strong>Create New Project</strong>. Running the analysis can take some time, so ensure your FASTQ files and image files are ready. The image should include the H&amp;E staining and the region of interest marked with dotted lines for Visium HD.</li><li>The output will include a <code>.cloupe</code> file, which you can open with Loupe Browser (v9.0.0).<br/>2.1. When identifying clusters, you can start with K‑means clustering. We chose 7 clusters; graph‑based clustering may yield more clusters but their biological identity may be uncertain.<br/>2.2. In the <strong>Features</strong> section, upload your marker list (in CSV format) or manually input markers. For example, here is the marker list we used:
Name | List
-- | --
CEACAM6 | Tumor
NKD1 | Tumor
KRT23 | Tumor
ECGBP | Goblet Cells

</li></ol><ul><li>Analysis Frameworks of 3rd party tools</li></ul><ol><li>stLearn, Squidpy, cell2location, StarDist for segmentation and integration.</li><li>SPIRAL, STalign, PRECAST for multi-sample alignment.</li><li>Banksy, Covet, Niche-DE for niche and spatial cluster analysis.</li><li>LIANA, CellPhoneDB, stLearn for cell–cell interaction analysis.</li><li>SPATA2 and stLearn also support trajectory inference.</li></ol><p>📘 Further Reading<br/>10x Genomics official guides:<br/>https://www.10xgenomics.com/analysis-guides</p>🗭 Workshop Overview  
Event: 10x Genomics Visium HD Spatial Gene Expression Data Analysis Workshop  
Date: Thursday, October 23, 2025 (9 AM – 4 PM)  
Location: MedSci II, Furstenberg Room 2710  
Instructor: Divya Kumar (Staff Scientist, Applied Bioinformatics, 10x Genomics)  

Please complete this short list of tasks before the event to ensure a smooth experience on the day of the workshop.  

1. Plan to bring a laptop (Windows or MacOS) to the event to participate  
2. Sign up for a 10X Cloud Analysis account: [[sign up or sign in](https://www.10xgenomics.com/products/cloud-analysis)](https://www.10xgenomics.com/products/cloud-analysis) (please reply All with the email you used to sign up so we can transfer a project to you for the workshop)  
3. Download and install the latest [[Loupe Browser](https://www.10xgenomics.com/products/loupe-browser/downloads)](https://www.10xgenomics.com/products/loupe-browser/downloads)  
4. Download the workshop data bundle (~8 GB): [[visium_hd_workshop_v1.4.zip](https://cf.10xgenomics.com/supp/spatial-exp/analysis-workshop/visium_hd_workshop_v1.4.zip)](https://cf.10xgenomics.com/supp/spatial-exp/analysis-workshop/visium_hd_workshop_v1.4.zip)  
5. Have a google account and be able to open [[Colab](https://colab.research.google.com/)](https://colab.research.google.com/). Optional but recommended: upgrade to Colab Pro (no cost for students and educators).  
6. Fill out the [pre-workshop survey](https://10xgenomics.co1.qualtrics.com/jfe/form/SV_e8O8eeI9SG3gQ98): [pre-workshop survey](https://10xgenomics.co1.qualtrics.com/jfe/form/SV_e8O8eeI9SG3gQ98)  
Here is the [[agenda](https://www.10xgenomics.com/analysis-guides/workshop-visium-hd-analysis)](https://www.10xgenomics.com/analysis-guides/workshop-visium-hd-analysis) for the workshop. We are looking forward to seeing you at the workshop!  

Kind regards,  
Divya  

🤫 Key Technical Notes  
1. Visium HD Technology  
Uses automated barcoding on an HD slide (6.5 mm area, 8 × 8 mm fiducial frame).  
Each slide has 2 × 2 µm barcoded squares, often binned to 8 × 8 µm to improve signal.  
Oocytes (~70–80 µm diameter) may span multiple bins.  
Read 1: UMI + Barcode  
Read 2: Probe sequence (LHS/RHS) + transcript (HD 3’ probe).  

2. Input Images for Space Ranger  
CytAssist image → alignment reference  
Brightfield H&E image → morphology  
Visium HD image → sequencing barcode capture  

⚙️ Data Processing with Space Ranger  
Cell Segmentation Workflow  
Two-step process:  
Nuclei detection from background.  
Barcode grouping around each nucleus to assign Cell IDs.  

Each nucleus defines a “cell bin,” with available bin sizes (2 µm, 8 µm, 16 µm, or custom).  
Segmentation uses high-resolution microscope images.  

* Running Space Ranger  

Option 1: 10x Cloud Analysis — [[cloud.10xgenomics.com/cloud-analysis](https://cloud.10xgenomics.com/cloud-analysis)](https://cloud.10xgenomics.com/cloud-analysis)  

Option 2: Local Linux system  
For large files, use the command-line uploader.  

* 🧹 Downstream & Community Tools  

Quality Control  
Manual alignment check.  
Explore community-developed tools for further analysis.  

* Tool Selection Tips  

Check literature citations.  
Review GitHub activity and issue tracking.  

* Analysis Framework with 10x Tools  

1. Navigate to https://cloud.10xgenomics.com (10x Genomics Cloud). The basic tier is free if you don't need to store data indefinitely; note that uploaded and analyzed data are retained only for a limited time. On the home page click **Go to Cloud Analysis**, then select **Create New Project**. Running the analysis can take some time, so ensure your FASTQ files and image files are ready. The image should include the H&E staining and the region of interest marked with dotted lines for Visium HD.  
2. The output will include a `.cloupe` file, which you can open with Loupe Browser (v9.0.0).  
2.1. When identifying clusters, you can start with K‑means clustering. We chose 7 clusters; graph‑based clustering may yield more clusters but their biological identity may be uncertain.  
2.2. In the **Features** section, upload your marker list (in CSV format) or manually input markers. For example, here is the marker list we used:  

    | Name | List |  
    | --- | --- |  
    | CEACAM6 | Tumor |  
    | NKD1 | Tumor |  
    | KRT23 | Tumor |  
    | ECGBP | Goblet Cells |  

* Analysis Frameworks of 3rd party tools  
1. stLearn, Squidpy, cell2location, StarDist for segmentation and integration.  
2. SPIRAL, STalign, PRECAST for multi-sample alignment.  
3. Banksy, Covet, Niche-DE for niche and spatial cluster analysis.  
4. LIANA, CellPhoneDB, stLearn for cell–cell interaction analysis.  
5. SPATA2 and stLearn also support trajectory inference.  

📘 Further Reading  
10x Genomics official guides:  
https://www.10xgenomics.com/analysis-guides