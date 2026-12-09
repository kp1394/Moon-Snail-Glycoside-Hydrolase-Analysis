# Moon-Snail-Glycoside-Hydrolase-Analysis
Analysis of glycoside hydrolase results from moon snail egg collar extracts and 610 whole cells

Analysis code for the manuscript:
Glycoside Hydrolase Activity Assays: Moon Snail Egg Collars

Authors on the manuscript:
K. Piedl, C. Orlando, J. A. Villalobos, P. Azadi, E. Mevers. Glycoside Hydrolases Produced by Flavobacteriaceae Impact the Structural Integrity of Moon Snail Egg Collars. Manuscript in prep for submission.


Overview
This repository contains the R Markdown notebook used to analyze glycoside hydrolase (GH) activity assays and to produce the assay figures for the manuscript. Final figure editing was performed in PowerPoint. 

Each assay incubates a sample with a p-nitrophenyl (pNP) glycoside substrate. When a glycoside hydrolase cleaves the substrate, it releases p-nitrophenol, which is measured over time. More p-nitrophenol means more enzyme activity against that sugar. 

Repository contents
Glycoside_Hydrolases.Rmd	(R Markdown notebook with all analyses and figures)
README.md	This file
LICENSE	License for the code
Data 

The data files will be added to this repository after the manuscript is submitted. The notebook reads the following CSV files:

Section	File
1	pNP-test-wholeCells-11082025_RStudio.csv
1	pNP-test-438-610.csv
1	610_cellfractions_bettergraph.csv
2	Supernatant_GHAssay_Avgs_corrected_pNPconc.csv
3	Texture_supernatant_long_stdError.csv
4	EggCollarProtein_rough.csv
Requirements
R (version 4.0 or later recommended)
R packages: dplyr, tidyr, ggplot2, tidyverse
RStudio (optional, but recommended for running R Markdown)

Install the packages in R with:

r
install.packages(c("tidyverse"))
(tidyverse includes dplyr, tidyr, and ggplot2.)

How to run
Download or clone this repository.
Download the data files and place them on your computer.
Open Glycoside_Hydrolases.Rmd in RStudio.
Update the file paths in each read.csv() call to match where you saved the data files. The paths in the notebook are relative to the author's working directory.
Run the notebook chunk by chunk, or click Knit to run it all and produce an HTML report.


Outputs:

Sections 2–4 each save a figure as a PDF in the working directory

Citation

If you use this code, please cite the manuscript above (citation will be updated on publication) and this repository via its Zenodo DOI.

Author

Karla Piedl, Mevers Lab, Department of Chemistry, Virginia Tech ORCID: 0009-0002-4110-6269

License

This code is released under the MIT License. See LICENSE for details.
