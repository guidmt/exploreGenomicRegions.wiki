### **Welcome to the exploreGenomicRegions wiki!**
**contact: malagoli@ingm.org**

**last update: 29/10/2015**

This is the official repository of exploreGenomicRegions. This is a tool R-based that allow the integration of omics data and their exploration. A bioinformatics challenge during the analysis of ChIP-seq data (and other omics data) is the integration of this data and the extraction of relevant biological information. In particular, the identification of chromatin domains and and their visualization. 

exploreGenomicsRegions allow:
* the integration of genomic data .bed based
* the identification of significant chromatin domains along the genome using a reference coordinates
* the visualization of this significant chromatins domains

working in progress:
* relation between chromatin domains and chromatin features (e.g. TSSs, genebody)
* integration with gene-expression data

Characteristics:
* R-based, the pipeline is not a R-package
*** dependency: **
_regioneR  _

_BSgenome.Mmusculus.UCSC.mm9 #or the genome that the user want to use_

_RColorBrewer_

_dendextend_

_**This tools is the beta version very distance to be the final versions**_