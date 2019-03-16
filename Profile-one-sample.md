The mOTUs profiler takes as input one or multiple fastq files. The input can be zipped in .gz or .bz2 format.
The output is a file with the relative abundance (or read counts) of the prokaryotic species found in the sample.

To profile samples we will use the command `profile`, type `motus profile` for the list of parameters.

Specify fastq input files
----
As fastq input is possible to provide paired end reads:
```
motus profile -f forward_reads.fastq -r reverse_reads.fastq
```

as well as single reads that comes from quality filtering:
```
motus profile -f forward_reads.fq -r reverse_reads.fq -s single_reads.fq
```

or only single reads if the sequencing was not performed with paired end reads:
```
motus profile -s single_reads.fq
```

Moreover, if the sample was divided in two (or more) lanes, is possible to profile all reads together:
```
motus profile -f for_r_lane1.fq,for_r_lane2.fq -r rev_r_lane1.fq,rev_r_lane2.fq
```

Specify the name of the sample
----

TO DO