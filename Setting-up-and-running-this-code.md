These are instructions for running this code at NERSC.
* Set up a sims distribution.  This is most easily accomplished using one of the cvmfs distributions available at NERSC.  A bash setup script to use `w_2019_17` would contain
```
# Use the /cvmfs distribution from IN2P3
LSST_DISTRIB=/cvmfs/sw.lsst.eu/linux-x86_64/lsst_distrib/w_2019_17
LSST_SIMS=/cvmfs/sw.lsst.eu/linux-x86_64/lsst_sims/sims_w_2019_17

EUPS_DIR="${LSST_DISTRIB}/eups/current"
source "${LSST_DISTRIB}/loadLSST.bash"

# Tell eups to also use the packages in lsst_sims on top of lsst_distrib
EUPS_PATH=$EUPS_PATH:"${LSST_SIMS}/stack/current"
```
* Clone this package, set it up, and build:
```
$ git clone git@github.com:jchiang87/sims_ci_pipe.git
$ cd sims_ci_pipe
$ setup -r .
$ scons
```