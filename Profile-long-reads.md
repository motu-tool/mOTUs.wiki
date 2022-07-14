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





## How to install mOTUs

mOTUs 3.0.3 is still not avaialable on bioconda (we are working on it!), but you can download it from pip:
```
python -m pip install motu-profiler
```

Note that you have to install the following dependencies manually:
* [python](https://www.python.org/downloads/) >=3.6.5
* [bwa](https://github.com/lh3/bwa) >=0.7.17
* [SAMtools](http://www.htslib.org/download/) >=1.6

For example using conda directly, or creating an environment through conda, like:
```
conda create -n motus303 python>=3.6.5 pip bwa>=0.7.17 samtools>=1.6
```






## Example and suggestions

You can try to run mOTUs on a mock community. To download the long reads use the following command:
```
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR932/000/SRR9328980/SRR9328980_subreads.fastq.gz
```

We first prepare the long read to run on mOTUs with:
```
motus prep_long -i SRR9328980_subreads.fastq.gz -o HiFi-ATCC-MSA-1003.fastq -no_gz
gzip HiFi-ATCC-MSA-1003.fastq # or "pigz -p 32 HiFi-ATCC-MSA-1003.fastq" if pigz is installed
```

Note: We compress the file manually due to performance issues with the python `gzip` module.


Run mOTUs with:

```
# We use -A to be consistent with the report shown below. -A doesn't change the profile, just the report type
# -t defines the number of threads
motus profile -A -s HiFi-ATCC-MSA-1003.fastq.gz -o HiFi-ATCC-MSA-1003.motus -t 32 -n HiFi-ATCC-MSA-1003
```

Explore the result:

```
cat HiFi-ATCC-MSA-1003.motus
```
