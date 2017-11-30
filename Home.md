# Home
Here is the main documentation for installing, modifying, and deploying the LandscapeSim API.

# Requirements
* 64-bit Python => 3.5.
* At least 8GB RAM, for geoprocessing.

# Installation
1. Clone the repository to the desired location on your machine using `git`.

2. Open a command line/terminal in the directory where you downloaded LandscapeSim.

2. Install the code dependencies - `pip install -r requirements.txt`.
    * LandscapeSim uses many geospatial libraries, the most notable of which are `rasterio` and `fiona`. On Windows, `pip` will not install these dependencies. You can install these dependencies by downloading a wheel from the [unofficial python wheels](www.lfd.uci.edu/~gohlke/pythonlibs/) for `rasterio` and `fiona`.
    * It is *highly* recommend to use a Python virtual environment to prevent library versioning conflicts.

3. If you have not already installed SyncroSim, you will need to obtain a version of SyncroSim that is compatible with LandscapeSim and install it on your machine.
    * The currently compatible version is `1.0.24`.
        * Updating LandscapeSim to be current with the latest version of SyncroSim is an [active issue](https://github.com/consbio/landscapesim/issues/1).
    * The [Windows version](https://www.dropbox.com/s/11r4qyz7jo4nyb2/syncrosim-windows-1-0-24-x64.zip?dl=0) can be installed using the packaged installer that comes with SyncroSim.
    * The [Linux version](https://www.dropbox.com/s/fj0ldk7sx7ivwed/syncrosim-linux-1-0-24-x64.zip?dl=0) and simply be unpacked into an empty directory.

4. Create a `custom.py` file within the `landscapesim_project/settings` directory. Within this file, set the following `django` settings variables:
    * `STSIM_EXE_PATH` - The path to the SyncroSim executable, `SyncroSim.Console.exe`.
        * On Windows, this is typically located within `C:/Program Files/SyncroSim/1/`.
        * On Linux, this is located within the directory where you unpacked SyncroSim.
    * `STSIM_LIBRARY_DIRECTORY` - The path to where you will create/move SyncroSim library files (with extension `.ssim`). This is where LandscapeSim will look for information when importing, configuring and running models.
    * `STSIM_MULTIPLIER_DIR` - The path to where LandscapeSim will create spatial transition multipliers that are created in the browser application.
    * `DATASET_DOWNLOAD_DIR` - The path to where data downloads will be created and served from.
    * `NC_SERVICE_DATA_ROOT` - The path to where `ncdjango`, a web-mapping server component for LandscapeSim, will create netCDF files from which to serve web map services from.
    * `NC_TEMPORARY_FILE_LOCATION` - The path where `ncdjango` will create temporary files.
5. Test your installation

# Adding Libraries

# Modifying Libraries



