
Type `motus` for more information on the software.

To execute the motus profiler you need to call `motus <command> [options]`. The possible values for *command* are: 
 *  [profile](https://github.com/motu-tool/mOTUs_v2/wiki/Profile), perform a taxonomic profiling (`map_tax` + `calc_mgc` + `calc_motu`);
 *  [merge](https://github.com/motu-tool/mOTUs_v2/wiki/Merge), append different profiles to create a table.

The `profile` command can be split in:
 *  [map_tax](https://github.com/motu-tool/mOTUs_v2/wiki/Map_tax), map reads to the marker gene database, and produce a SAM/BAM file;
 *  [calc_mgc](https://github.com/motu-tool/mOTUs_v2/wiki/Calc_mgc), aggregate reads from the same marker gene cluster (mgc) and it outputs the mgc abundance table. It uses the SAM/BAM file produced by `map_tax`;
 *  [calc_motu](https://github.com/motu-tool/mOTUs_v2/wiki/Calc_motu), from a mgc abundance table (created by `calc_mgc`), produce the mOTUs abundance table;


#### Usage
 *  [How to choose the input parameters](https://github.com/motu-tool/mOTUs_v2/wiki/Input-parameters)
 *  [The resulting profile](https://github.com/motu-tool/mOTUs_v2/wiki/The-resulting-profile)

