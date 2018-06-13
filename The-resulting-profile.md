The result that you obtain from ```motus profile``` or ```motus calc_motu``` is a profile with three headers that start with ```#```. After these three lines you have the taxa id/name and read count values.

When you profile at the mOTU level, you get 2 tab-separated columns: FIrst NCBI_consensus_name[mOTUs_id] and second the relative abundance value. For example, the result of ```motus profile -s test1_single.fastq -n test1``` is:
```
# git tag version 2.0.0 |  motus version 2.0.0 | map_tax 2.0.0 | gene database: nr2.0.0 | calc_mgc 2.0.0 -y insert.scaled_counts -l 75 | calc_motu 2.0.0 -k mOTU -g 3 | taxonomy: ref_mOTU_2.0.0 meta_mOTU_2.0.0
# call: python mOTUs_v2/motus profile -s test1_single.fastq -n test1
#consensus_taxonomy	test1
Kandleria vitulina [ref_mOTU_v2_0001]	0.0688211617
Methyloversatilis universalis [ref_mOTU_v2_0002]	0.0000000000
Megasphaera genomosp. [ref_mOTU_v2_0003]	0.0234955832
```

You can easily remove the first two rows with:
```bash
tail -n+3 taxonomic_profiling.txt
```

## Print the result as counts

As default we print the result as relative abundance. With ```-c``` is possible to print the result as counts. For example, the result of ```motus profile -s test1_single.fastq -n test2 -c``` is:
```
# git tag version 2.0.0 |  motus version 2.0.0 | map_tax 2.0.0 | gene database: nr2.0.0 | calc_mgc 2.0.0 -y insert.scaled_counts -l 75 | calc_motu 2.0.0 -k mOTU -g 3 -c | taxonomy: ref_mOTU_2.0.0 meta_mOTU_2.0.0
# call: python mOTUs_v2/motus profile -s test1_single.fastq -n test2 -c
#consensus_taxonomy	test2
Kandleria vitulina [ref_mOTU_v2_0001]	36
Methyloversatilis universalis [ref_mOTU_v2_0002]	0
Megasphaera genomosp. [ref_mOTU_v2_0003]	12
```


## Change the taxonomy level

With ```-k``` is possible to change the taxonomy level. For example, the result of ```motus profile -s test1_single.fastq -n test3 -k class``` is:
```
# git tag version 2.0.0 |  motus version 2.0.0 | map_tax 2.0.0 | gene database: nr2.0.0 | calc_mgc 2.0.0 -y insert.scaled_counts -l 75 | calc_motu 2.0.0 -k class -g 3 | taxonomy: ref_mOTU_2.0.0 meta_mOTU_2.0.0
# call: python mOTUs_v2/motus profile -s test1_single.fastq -n test3 -k class
#consensus_taxonomy	test3
Mamiellophyceae	0.0000000000
Chthonomonadetes	0.0557659685
Cyanobacteria	0.0090374928
```

Note that now there are only two columns (consensus names and values).

## Add the NCBI taxonomy id

With ```-p``` you add the NCBI taxonomy id to the profile. Hence you will have 3 columns when profiling at the level of the mOTUs, and two otherwise. For example, the result of ```motus profile -s test1_single.fastq -n test4 -p``` is:
```
# git tag version 2.0.0 |  motus version 2.0.0 | map_tax 2.0.0 | gene database: nr2.0.0 | calc_mgc 2.0.0 -y insert.scaled_counts -l 75 | calc_motu 2.0.0 -k mOTU -g 3 -p | taxonomy: ref_mOTU_2.0.0 meta_mOTU_2.0.0
# call: python mOTUs_v2/motus profile -s test1_single.fastq -n test4 -p
#consensus_taxonomy	NCBI_tax_id	test4
Kandleria vitulina [ref_mOTU_v2_0001]	1630	0.0688211617
Methyloversatilis universalis [ref_mOTU_v2_0002]	378211	0.0000000000
Megasphaera genomosp. [ref_mOTU_v2_0003]	699192	0.0234955832
```

## Print the full rank taxonomy
With -q you can print the full rank taxonomy (up to the one selected with ```-k```). For example, the result of ```motus profile -s test.fq -n test5 -k class -q``` is:
```
# git tag version 0.4 |  motus version 0.4 | map_tax 0.4 | gene database: nr0.4 | calc_mgc 0.4 -y insert.scaled_counts  | calc_motu 0.4 -k class -g 3 -q | taxonomy: refOTU_0.4 metaOTU_0.4
# call: python /bin/mOTUs_v2/motus profile -s test.fq -n test5 -k class -q
#consensus_name	test5
k__Archaea|p__Nanoarchaeota|c__Nanoarchaeota class incertae sedis	36
k__Archaea|p__Crenarchaeota|c__Thermoprotei	1278
k__Archaea|p__Crenarchaeota|c__Crenarchaeota class incertae sedis [YNPFFA]	0
```

If you add ```-p``` you will get the full rank of NCBI taxonomy ids. Calling ```motus profile -s test.fq -n test6 -k class -q -p``` will produce:
```
# git tag version 0.4 |  motus version 0.4 | map_tax 0.4 | gene database: nr0.4 | calc_mgc 0.4 -y insert.scaled_counts  | calc_motu 0.4 -k class -g 3 -q -p | taxonomy: refOTU_0.4 metaOTU_0.4
# call: python /bin/mOTUs_v2/motus profile -s test.fq -n test6 -k class -q -p
#consensus_name	NCBI_tax_id	test6
k__Archaea|p__Nanoarchaeota|c__Nanoarchaeota class incertae sedis	2157|192989|NA	36
k__Archaea|p__Crenarchaeota|c__Thermoprotei	2157|28889|183924	1278
k__Archaea|p__Crenarchaeota|c__Crenarchaeota class incertae sedis [YNPFFA]	2157|28889|NA	0
```