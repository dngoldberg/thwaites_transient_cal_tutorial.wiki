This page carries instructions on obtaining the MITgcm source as well as the Tapenade automatic differentiation tool; Also mentioned are key cryosphere data sources that will be used to generate input files for STREAMICE. A good place to store these are in your `/[username]/scratch/` or your `/exports/csce/datastore/geos/users/[username]/` directory (the first is not backed up, the second is).

_**Please note this wiki anticipates the use of Edinburgh GeoScience linux servers, and so there are references to file servers, etc; if you are using a different system, adapt your workflow accordingly**._

# MITgcm

The best way to obtain MITgcm is from the [official github repository](https://github.com/MITgcm/MITgcm). If you aim to make pull requests to MITgcm, it is best to first fork a copy of the repository, and then clone this. Keep this in a separate location from the `thwaites_transient_cal_tutorial` repository.

Once you have cloned MITgcm, it will be helpul to add the line
`export MITGCM_ROOTDIR=[path to MITgcm clone]`
to your `.bashrc` file (or suitable config file). This enables you to compile MITgcm from anywhere on your file system. (Remember to log out and log in, or `source ./bashrc`, after any change to this file.)

# TAPENADE

MITgcm makes use of the [TAPENADE](https://tapenade.gitlabpages.inria.fr/userdoc/build/html/tapenade/tutorial.html) software for automatic differentiation. TAPENADE is free for academic users. A robust way to obtain is via the gitlab repository [https://gitlab.inria.fr/tapenade/tapenade/](https://gitlab.inria.fr/tapenade/tapenade/), which allows you to clone the source similarly to github, which can then be built using the `./gradlew` command. Care must be taken as newer commits to the repository may contain errors; This tutorial was built using a 16 June 2026 commit. To obtain and build tapenade, use the following:

```
git clone git@gitlab.inria.fr:tapenade/tapenade.git
git checkout 2dda10506be5d408027b34441561c8dc26d86851 
./gradlew
```

The gradle build WILL fail, but only when building the documentation; it should build the binaries. After this is done, add this line to your `.bashrc` file:
`export PATH=$PATH:[tapenadir]/bin` 
where `tapenadir` is your cloned directory.

# Data Sources
A number of cryospheric, publicly available data sets will be used to generate inputs. We list them here, as well as detail on how to obtain them.

### Bedmachine-Antarctica
Used for bathymetry, but also provides helpful arrays such as ice-cover masks, firn thickness and geoid. Available at [https://nsidc.org/data/nsidc-0756/versions/4](https://nsidc.org/data/nsidc-0756/versions/4). 

_Note: this tutorial was run using BedMachine v3 which is no longer available. But the differences should be minimal._ 

### Bamber DEM
This is a satellite radar and lidar combined DEM of Antarctica, with a different reference geoid from BedMachine and not corrected for firn depth, with nominal date of 2004. We will use it for initial thickness. It can be obtained at [https://nsidc.org/data/nsidc-0422/versions/1](https://nsidc.org/data/nsidc-0422/versions/1).

### MEaSUREs InSAR Mosaic, v2
This product is used for velocity-based snapshot calibration, and covers all of Antarctica at 450m resolution. It can be obtained from [https://nsidc.org/data/nsidc-0484/versions/2](https://nsidc.org/data/nsidc-0484/versions/2)

### MEaSUREs Amundsen annual velocities
This is an extension of [https://nsidc.org/data/nsidc-0545/versions/1](https://nsidc.org/data/nsidc-0545/versions/1) but with annual velocities up to 2017; it is used to generate constraints for transient calibration. I can share the file with permission.

### CPOM surface elevation change (dhdt)
This tutorial uses a 5-km product of mean Antartcic dhdt over 5-year intervals, described in 

Shepherd, A., Gilbert, L., Muir, A. S., Konrad, H., McMillan, M., Slater, T., et al. (2019). Trends in Antarctic Ice Sheet elevation and mass. Geophysical Research Letters, 46, 8174–8183. https://doi.org/10.1029/2019GL082182

It was previously available [here](https://www.cpom.ucl.ac.uk/csopr/icesheets2/) and seems to have been warehoused. I can provide it; it is used to generate constraints for transient calibration.

### RACMO 2.3 Surface mass balance
This can be obtained either on line or by emailing the RACMO group but I have a processed .mat file i can share.

### Ice temperature
STREAMICE does not have a thermodynamic model for the ice sheet (*yet*). To have an initial guess for ice stiffness, a published estimate of 3D ice temperature is used, based on

Van Liefferinge, B., & Pattyn, F. (2013). Using ice-flow models to evaluate potential sites of million year-old ice in Antarctica. Climate of the Past Discussions, 9 (3). doi: http://dx.doi.org/10.5194/cp-9-2335-2013

This file must be obtained from the authors; as they have shared it with me, I can provide it.



