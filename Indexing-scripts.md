This page shows how to run the scripts to generate two types of indexes:

_Sequence_ and _analysis_ indexes

## Sequence indexes
The script used to create a sequence index is named `create_seq_index.py`, it is run in the following way:

```
create_seq_index.py --studies SRP000031 --output 1000genomes_pilot1.sequence.index -s settings.ini
```
Where:

* `--studies:` is the ENA study accession id (or ids if multiple comma-separated study ids are passed) that will be included in the index
* `--output:` is the file name given to the new index
* `-s:` file with the configuration settings to run this script

## Analysis index
The script used to create an analysis index is named `create_analysis_index`, it is run in the following way:
```
create_analysis_index.py --studies ERP124807 --output bionano.analysis.index -s settings.ini
```
Where:

* `--studies:` is the ENA study accession id (or ids if multiple comma-separated study ids are passed) that will be included in the index
* `--output:` is the file name given to the new index
* `-s:` file with the configuration settings to run this script

