[BSgenome](https://bioconductor.org/packages/release/bioc/html/BSgenome.html) is a required dependency for TSSr analysis. You can check on <a href="https://kasperdanielhansen.github.io/genbioconductor/html/BSgenome.html" target="_blank">Here</a> [here](https://kasperdanielhansen.github.io/genbioconductor/html/BSgenome.html) whether the species you want to analyze already has a ready-made BSgenome. If so, congratulations! You can simply install and load it like this:
```
# install BSgenome via BiocManager
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")
BiocManager::install("BSgenome")

# install the package you need, take BSgenome.Scerevisiae.UCSC.sacCer3 as example:
if (!requireNamespace("BSgenome.Scerevisiae.UCSC.sacCer3", quietly = TRUE))
  BiocManager::install("BSgenome.Scerevisiae.UCSC.sacCer3")

# load BSgenome and BSgenome.Scerevisiae.UCSC.sacCer3
library(BSgenome)
library(BSgenome.Scerevisiae.UCSC.sacCer3)
```
Of course, you can use BSgenome to check the available package like:
```
library(BSgenome)
available.genomes()
```
