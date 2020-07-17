## Setting up and running this code
These are instructions for running this code at NERSC.
* Set up a sims distribution.  This is most easily accomplished using one of the cvmfs distributions available at NERSC.  A bash setup script to use `w_2020_24` would contain
```
module load gcc/6.1.0
# Use the /cvmfs distribution from IN2P3
LSST_DISTRIB=/cvmfs/sw.lsst.eu/linux-x86_64/lsst_distrib/w_2020_24
LSST_SIMS=/cvmfs/sw.lsst.eu/linux-x86_64/lsst_sims/sims_w_2020_24

EUPS_DIR="${LSST_DISTRIB}/eups/current"
source "${LSST_DISTRIB}/loadLSST.bash"

# Tell eups to also use the packages in lsst_sims on top of lsst_distrib
EUPS_PATH=$EUPS_PATH:"${LSST_SIMS}/stack/current"

setup lsst_sims
```
* Install and set up imSim:
```
git clone git@github.com:LSSTDESC/imSim.git
cd imSim
setup -r .
scons
cd ..
```
* Clone this package, set it up, and build:
```
git clone git@github.com:jchiang87/sims_ci_pipe.git
cd sims_ci_pipe
setup -r .
scons
cd ..
```
* Note that you only need to build imSim and sims_ci_pipe once, but you will need to repeat the `setup -r .` to setup the environment for each new shell.

----

## Generating star-grid instance and reference catalogs and running `imsim.py`
The [make_star_grid_instcat.py](../../bin.src/make_star_grid_instcat.py) script uses an existing instance catalog as input to specify the WCS info and magnitude distribution (derived from the stars in the visits) for generating the properties of the grid of stars.

You can do this using one of the instance catalogs shipped with `sims_ci_pipe`:
```
make_star_grid_instcat.py sims_ci_pipe/data/instcats/phosim_cat_479028.txt --detectors 93 94 95
```
This will generate catalogs for the three listed detectors (i.e., `R22_S10`, `R22_S11`, and `R22_S12`).  If the `--detectors` option is omitted, then catalogs covering all 189 detectors will be created.

In this example, the script will generate a new instance catalog directory called `v479028-i_grid` that contains a `phosim_cat*.txt` and `star_grid*.txt` file.  One can then run `imsim.py` like this
```
imsim.py v479028-i_grid/phosim_cat_479028.txt --sensors "R:2,2 S:1,0" --psf Atmospheric --outdir fits
imsim.py v479028-i_grid/phosim_cat_479028.txt --sensors "R:2,2 S:1,1" --psf Atmospheric --outdir fits
imsim.py v479028-i_grid/phosim_cat_479028.txt --sensors "R:2,2 S:1,2" --psf Atmospheric --outdir fits
```
Based on timing information from July 2020, each imSim run takes ~25 minutes on cori. To perform a faster run (~1 min), you can turn off the silicon detector model (`--disable_sensor_model`) and switch to a Gaussian PSF (`--psf DoubleGaussian`).

----
## Running `processCcd.py` at NERSC on Run2.1i data

* Setup the `lsst_distrib` package for access to the full DM stack
```
setup lsst_distrib
```
* Create a data repo for the DM code to use:
```
mkdir repo
echo lsst.obs.lsst.imsim.ImsimMapper > repo/_mapper
```
* Ingest the `raw` image files:
```
ingestImages.py repo fits/lsst_a*.fits
```
The second argument can be any glob string that provides a list of `raw` image files.

* Make a symlink to the Run2.2i `CALIB` folder:
```
ln -s /global/cfs/cdirs/lsst/production/DC2_ImSim/Run2.2i/desc_dm_drp/v19.0.0-v1/CALIB repo/
```
* You now need to ingest the reference catalogs.

If you are using the star-grid reference catalog, it will need to be ingested into the data repo, and a configuration from the [ImageProcessingPipelines](https://github.com/LSSTDESC/ImageProcessingPipelines) repo will be required.  That package needs to be checked out to the `dc2/run2.2` branch:
```
git clone git@github.com:LSSTDESC/ImageProcessingPipelines.git
cd ImageProcessingPipelines
git checkout dc2/run2.2
cd ..
```
and then one can run the ingest script:
```
ingestReferenceCatalog.py repo reference_catalog_v479028-i.txt --configfile ImageProcessingPipelines/config/DC2_run22_ingestRefConfig.py
```
If instead you are analyzing Run2.2i sky exposures, you just need to symlink the Run2.2i `ref_cats` folder:
```
ln -s /global/cfs/cdirs/lsst/production/DC2_ImSim/Run2.2i/desc_dm_drp/v19.0.0-v1/ref_cats repo/
```
* Run `processCcd.py`. 
```
processCcd.py repo --rerun test --id visit=479028 detector=93..94
```
* Run with brighter-fatter (BF) kernel correction developed by [Craig Lage](@craiglagegit).
Start by linking the brighter-fatter kernel data. Note, that this is out of date for the recent stack versions (i.e., `w_2020_24` that we are using above)
```
ln -s /global/cfs/cdirs/lsst/production/DC2_ImSim/Run2.2i/desc_dm_drp/v19.0.0-v1/calibrations repo/
```
The `isr.doBrighterFatter` config can be used to enable the correction:
```
processCcd.py repo --rerun bf_test --id visit=479028 detector=93..94 --config isr.doBrighterFatter=True
```