Clone the motus repository:
```bash
git clone https://github.com/motu-tool/mOTUs_v2.git
```

Run `setup.py`:
```bash
python mOTUs_v2/setup.py 
```

There are four steps:
1. Download the ZIP motus database. You need the [Request library for Python](http://docs.python-requests.org/en/master/).
2. Extract the files into db_mOTU directory.
3. Remove the ZIP archive.
4. Create a file with the motus tool version information

It is recommended to add the git repository to the system path.

You can run `test.py` to check the motus installation and pre-requisites:
```bash
python mOTUs_v2/test.py 
```

The expected result for no errors is:
```bash
 ------------------------------------------------------------------------------
|                               TEST MOTUS TOOL                                |
 ------------------------------------------------------------------------------

1-- ran setup.py: done

2-- Tools and versions:
- python:    correct
- bwa:       correct
- samtools:  correct
- metaSNV:   correct

3-- Taxonomy profiling test:
- Run motus (-v 1, only error messages):
- end motus call

Check resulting profile: correct
```
