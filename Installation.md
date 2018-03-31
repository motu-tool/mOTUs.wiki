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

Finally, it is recommended to add the git repository to the system path.