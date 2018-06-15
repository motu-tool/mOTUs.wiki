![motu_logo](https://github.com/motu-tool/mOTUs_v2/blob/master/motu_logo.png)

mOTUs profiler
========

The mOTUs profiler is a computational tool that estimates relative abundance of known and currently unknown microbial community members using metagenomic shotgun sequencing data. The profiling method is based on ~100,000 universal single-copy marker genes that have been extracted from more than 3,000 metagenomic samples and ~25,000 reference genomes.

### Installation
Look at [Installation wiki](https://github.com/motu-tool/mOTUs_v2/wiki/Installation) for more information.

### Workflow

![simple_workflow](https://oc.embl.de/index.php/s/NrTQNIEYGLiMC92/download)

Taxonomic profiling
--------

Type `motus` for more information on the software.

To execute the motus profiler you need to call `motus <command> [options]`. The possible values for *command* are: 
 *  [profile](https://github.com/motu-tool/mOTUs_v2/wiki/Profile), perform a taxonomic profiling (`map_tax` + `calc_mgc` + `calc_motu`);
 *  [merge](https://github.com/motu-tool/mOTUs_v2/wiki/Merge), append different profiles to create a table.

The `profile` command can be split in:
 *  [map_tax](https://github.com/motu-tool/mOTUs_v2/wiki/Map_tax), map reads to the marker gene database, and produce a SAM/BAM file;
 *  [calc_mgc](https://github.com/motu-tool/mOTUs_v2/wiki/Calc_mgc), aggregate reads from the same marker gene cluster (mgc) and it outputs the mgc abundance table. It uses the SAM/BAM file produced by `map_tax`;
 *  [calc_motu](https://github.com/motu-tool/mOTUs_v2/wiki/Calc_motu), from a mgc abundance table (created by `calc_mgc`), produce the mOTUs abundance table;


#### Usage
 *  [The resulting profile](https://github.com/motu-tool/mOTUs_v2/wiki/The-resulting-profile)



SNV calling
--------

To execute the motus profiler you need to call `motus <command> [options]`. The possible values for *command* are: 
 *  [map_snv](https://github.com/motu-tool/mOTUs_v2/wiki/Map_snv), map reads to the marker gene database, and produce a BAM file suitable for metaSNV;
 *  [snv_call](https://github.com/motu-tool/mOTUs_v2/wiki/Snv_call), SNV calling using metaSNV;