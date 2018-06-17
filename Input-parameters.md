The input parameters that have an effect on the resulting taxonomic profile are:
* number of marker genes cutoff (`-g`). Every mOTU is composed of 10 marker genes and the read count of the mOTU is calculated as the median of the read counts of the genes that are different from zero. The parameter `-g` defines the minimum number of genes that have to be different from zero.
* minimum length of the alignment (`-l`)
* type of read counts (`-y`)