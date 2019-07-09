Welcome to the sims_ci_pipe wiki!

## Setting up and running this code
These are instructions for running this code at NERSC.
* Set up a sims distribution.  This is most easily accomplished using one of the cvmfs distributions available at NERSC.  A bash setup script to use `w_2019_17` would contain
```
module load gcc/6.1.0
# Use the /cvmfs distribution from IN2P3
LSST_DISTRIB=/cvmfs/sw.lsst.eu/linux-x86_64/lsst_distrib/w_2019_23
LSST_SIMS=/cvmfs/sw.lsst.eu/linux-x86_64/lsst_sims/sims_w_2019_23

EUPS_DIR="${LSST_DISTRIB}/eups/current"
source "${LSST_DISTRIB}/loadLSST.bash"

# Tell eups to also use the packages in lsst_sims on top of lsst_distrib
EUPS_PATH=$EUPS_PATH:"${LSST_SIMS}/stack/current"

setup lsst_sims
```
* Install and set up imSim:
```
$ git clone git@github.com:LSSTDESC/imSim.git
$ cd imSim
$ setup -r .
$ scons
$ cd ..
```
* Clone this package, set it up, and build:
```
$ git clone git@github.com:jchiang87/sims_ci_pipe.git
$ cd sims_ci_pipe
$ setup -r .
$ scons
$ cd ..
```
----

## Generating star-grid instance and reference catalogs and running `imsim.py`
The [make_star_grid_instcat.py](../../bin.src/make_star_grid_instcat.py) script uses an existing instance catalog as input to specify the WCS info and magnitude distribution (derived from the stars in the visits) for generating the properties of the grid of stars.

At NERSC, one can make a local copy of a Run2.1i instance catalog:
```
$ tar xzf /global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/instCat/00677003to00741642/00734193.tar.gz
$ make_star_grid_instcat.py 00734193/phosim_cat_734193.txt --detectors 93 94 95
```
This will generate catalogs for the three listed detectors (i.e., `R22_S10`, `R22_S11`, and `R22_S12`).  If the `--detectors` option is omitted, then catalogs covering all 189 detectors will be created.

In this example, the script will generate a new instance catalog directory called `v734193-i_grid` that contains a `phosim_cat*.txt` and `star_grid*.txt` file.  One can then run `imsim.py` like this
```
$ imsim.py v734193-i_grid/phosim_cat_734193.txt --sensors "R:2,2 S:1,1" --psf Atmospheric --outdir fits
```

----
## Running `processCcd.py` at NERSC on Run2.1i data
1. Create a data repo for the DM code to use:
```
$ mkdir repo
$ echo lsst.obs.lsst.imsim.ImsimMapper > repo/_mapper
```
2. Ingest the `raw` image files:
```
$ ingestImages.py repo fits/lsst_a*.fits
```
The second argument can be any glob string that provides a list of `raw` image files.

3. Make a symlink to the Run2.1i `CALIB` folder:
```
$ ln -s /global/cscratch1/sd/descdm/DC2/Run2.1i/w_2019_19/CALIB repo/CALIB
```
4. If you are using the star-grid reference catalog, it will need to be ingested into the data repo, and a configuration from the [ImageProcessingPipelines](https://github.com/LSSTDESC/ImageProcessingPipelines) repo will be required.  That package needs to be checked out to the `dc2/run2.1` branch:
```
$ git clone git@github.com:LSSTDESC/ImageProcessingPipelines.git
$ cd ImageProcessingPipelines
$ git checkout dc2/run2.1
$ cd ..
```
and then one can run the ingest script:
```
$ ingestReferenceCatalog.py repo reference_catalog_v734193-i.txt --configfile ImageProcessingPipelines/config/DC2_run21_ingestRefConfig.py
```
5. For analyzing Run2.1i sky exposures, one just needs to symlink the Run2.1i ref_cats folder:
```
$ ln -s /global/cscratch1/sd/descdm/DC2/Run2.1i/w_2019_19/ref_cats repo/ref_cats
```
6. Symlink the BF kernel data. The BF kernels derived using Craig's branch are in `/global/cscratch1/sd/jchiang8/desc/dev/bf_kernels_run2.1i/C04_kernels`:
```
$ ln -s /global/cscratch1/sd/jchiang8/desc/dev/bf_kernels_run2.1i/C04_kernels repo/calibrations
```
7. Running `processCcd.py`. 
The `isr.doBrighterFatter` config can be used to enable or disable the correction:
```
$ processCcd.py repo --rerun bf_test --id visit=734193 detector=93..94 --config isr.doBrighterFatter=True
```
