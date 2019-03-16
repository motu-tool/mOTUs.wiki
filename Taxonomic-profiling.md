1. [Profile one sample](https://github.com/motu-tool/mOTUs_v2/wiki/Profile-one-sample);
2. [Merge profiles into a table](https://github.com/motu-tool/mOTUs_v2/wiki/Merge-profiles-into-a-table);
3. [Explain the resulting profile](https://github.com/motu-tool/mOTUs_v2/wiki/Explain-the-resulting-profile);
4. [Parameters to change the resulting profiles](https://github.com/motu-tool/mOTUs_v2/wiki/The-resulting-profile)
5. [Increase precision or recall](https://github.com/motu-tool/mOTUs_v2/wiki/Input-parameters)
6. [Advance usage](https://github.com/motu-tool/mOTUs_v2/wiki/Advance-usage)

#### Usage

Type `motus` for more information on the software.

To execute the motus profiler you need to call `motus <command> [options]`. The possible values for *command* are: 
 *  [profile](https://github.com/motu-tool/mOTUs_v2/wiki/Profile), perform a taxonomic profiling (`map_tax` + `calc_mgc` + `calc_motu`);
 *  [merge](https://github.com/motu-tool/mOTUs_v2/wiki/Merge), append different profiles to create a table.

The `profile` command can be split in:
 *  [map_tax](https://github.com/motu-tool/mOTUs_v2/wiki/Map_tax), map reads to the marker gene database, and produce a SAM/BAM file;
 *  [calc_mgc](https://github.com/motu-tool/mOTUs_v2/wiki/Calc_mgc), aggregate reads from the same marker gene cluster (mgc) and it outputs the mgc abundance table. It uses the SAM/BAM file produced by `map_tax`;
 *  [calc_motu](https://github.com/motu-tool/mOTUs_v2/wiki/Calc_motu), from a mgc abundance table (created by `calc_mgc`), produce the mOTUs abundance table;

