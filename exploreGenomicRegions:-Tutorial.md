This is a tutorial with the aims to help the user to use exploreGenomicRegions:
#Upload the data  
Before to upload the data that you want use for your analysis, load the R-packages that use exploreGenomicRegions to perform the analysis. Here we used the genome of Mmusculus.mm9 but the user can use other genomes that are available on bioconductor. 

    library(rtracklayer)
    library(regioneR)
    library(BSgenome.Mmusculus.UCSC.mm9)
    require(RColorBrewer)
    library('dendextend')

One times that the packages are loaded, use source function to upload the functions of explroeGenomicRegions:
    source("loadBedFile.R")
    source("getPvalueMatrix.R")
    source("plotTriangleHeatmap.R")
    source("extractQuantile.R")
    source("cutHclust.R")
## Find overlap with a reference bed files
The first function that the user must use is loadBedFile. Given a reference bed file (e.g. coordinate of enhancers regions), the script estimate the overlap with others genomic regions, the p.values of overlap. 
This function require several arguments:

* **sampleinfo_file**: a tab delimited file with the name of the files and alias for these. The alias will be used for plots. 
* **reference_tab**: a bed file of the reference genomic regions
* **dir_reference_tab**: directory that contain the reference bed file
* **dir_files_bed**: the directory with the others bed files
*** genome**: the genome to use during the analysis
* **perm_number**: the number of permutation to use to conduct the analysis and estimate the p-values between overlapped regions
* **output_dir**:directory where you want save the analysis

    results_overlap<-  loadBedFile(sampleinfo_file="sampleinfo_file_integrationbed_example.txt",reference_tab="myreference_file.bed", dir_reference_tab="directory_bed_reference",dir_files_bed="directory_befiles",genome="mm9",perm_number=1,output_file="test_integration",output_dir="output_dir")

output:
* matrix that report overlaps between the reference genome and bed files (binary 1/00)
* an object that contain the matrix, a vector with the p-values
* an .RData with the results of loadBedFile

## Create a matrix with the p-values
To create a matrix with the p-values of overlaps between genomic regions, the user can use matrixpvalue. 
This function require the object results_overlap create before with loadBedfile and the sampleinfo file used before. 

    matrixpvalue<-getPvalueMatrix(results_overlap=results_overlap,tabinfofile=tabinfofile)

## To create the plot use plotTriangleHeatmap. 
    clustering<-plotTriangleHeatmap(matrixpvalue=matrixpvalue,results_overlap=results_overlap,output="test")