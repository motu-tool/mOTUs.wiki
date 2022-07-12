Since mOTUs 3.0.3 it is possible to profile long reads with mOTUs.

Given a long read fasta file (let's say `long_reads.fasta`), you need to first run:
```
motus prep_long -i long_reads.fasta -o converted_long_reads.fasta.gz
```

to split the long reads into shorter reads that can be profiled by a default mOTUs `profile` call like:
```
motus profile -s converted_long_reads.fasta.gz
```

Note that the command `prep_long` works on both fasta and fastq files, as well as on .gz files.