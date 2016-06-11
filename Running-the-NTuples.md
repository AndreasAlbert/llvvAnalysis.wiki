## Running via CRAB

The NTuples are produces using `MainAnalyzer.cc`. The data sets currently used in the analysis are listed in `data/skimlist_80X.txt`. The script `setupCrabDirectories.py` may be used to create CRAB config files for all of the samples in the skim list. Here's an example:

`python scripts/setupCrabDirectories.py SKIMTAG --workarea /some/local/path  -s T2_US_WHATEVER -o /store/user/aalbert/something/`

What do the options do?
* `SKIMTAG` is an identifying string that allows you to recognize your skim later on to avoid confusion when managing multiple skims under the same top directory.
* `--workarea /some/local/path` defines where the CRAB config files will be created. Sub folders will created below this top directory.
* `-s T2_US_WHATEVER` sets the T2 site where CRAB will place the output files.
* `-o /store/user/aalbert/something/` is the output path on the T2 site.

The script will create a folder called `cfg` contains the CRAB config files, which are ready to be submitted.

## Merging the output

After your CRAB jobs have finished, the many CRAB output files must be merged to conform to the splitting scheme as defined in the `sample_*.json` file. To do this, let CRAB copy the output to your local machine and then use the `mergeSkimOutput.py` script. For example, if you have tupled the ZZTo2L2Nu samples, they will be in a folder called crab_MC13TeV_ZZTo2L2Nu:

`crab out -d /path/to/crab_MC13TeV_ZZTo2L2Nu
python scripts/mergeSkimOutput.py /path/to/crab_MC13TeV_ZZTo2L2Nu`

The splitting information will automatically be read from the json file. The merged output will be created in a sub folder of the directory from which mergeSkimOutput is called (`./out/`).

