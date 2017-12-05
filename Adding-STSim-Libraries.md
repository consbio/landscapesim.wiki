# Adding a library
LandscapeSim has a few utilities for allowing new ST-Sim libraries, created using [SyncroSim](http://syncrosim.com), to be imported into the tool. These utilities are written using [Django's management commands](https://docs.djangoproject.com/en/1.11/howto/custom-management-commands/), which allows for simple utility scripts to be created for running new tasks and manipulating data creation/manipulation from Python.

The main utilities available are as follows:
## [`add_library`](https://github.com/consbio/landscapesim/blob/master/landscapesim/management/commands/add_library.py)
This is the main utility command for importing a ST-Sim library/database into LandscapeSim. It combs through the majority of the database and captures a snapshot of the library configuration, allowing it to be both served up to other applications as a REST endpoint, as well as provide a way to create other scenarios with similar combinations and configurations, while maintaining the original structure of the database file.

An example command looks like the following:

`python manage.py add_library <name> <file>`
* `name`: Name you want to identify with the library within LandscapeSim.
* `file`: Filename of the SyncroSim database file (i.e. with extension `.ssim`) located within the `STSIM_LIBRARY_DIRECTORY` specified within `landscapesim_project/settings/custom.py`. See the [installation](https://github.com/consbio/landscapesim/wiki/Installation#install-instructions) instructions for more information on how this is set up.
* For scenarios that have spatial data information included as part of the model, the related `.ssim.input` and `.ssim.output` directories with the same name as the database file should be located within the same directory as the database file.
    * **This will allow LandscapeSim to pick up those spatial inputs and convert them into map services.**
* For example, given a directory located at `C:\Users\taylor.mutch\Documents\landscapesim\stsim-libs`, the corresponding directory structure should look something like this:
    ```
    ... The SyncroSim database file ...
    ├───LandscapeSimulatorCastleCreek.ssim

    ... Input scenarios ...
    ├───LandscapeSimulatorCastleCreek.ssim.input
        ├───Project-2
        │   └───Spatial
        ├───Scenario-210
        │   ├───STSim_InitialConditionsSpatial
        │   └───STSim_TransitionSpatialMultiplier
        ├───Scenario-214
            └───STSim_InitialConditionsSpatial

    ... Output scenarios ...
    ├───LandscapeSimulatorCastleCreek.ssim.output
        ├───Scenario-424
                └───Spatial

    ```

## [`add_region`](https://github.com/consbio/landscapesim/blob/master/landscapesim/management/commands/add_region.py)
This commands allows users to import vector/polygon data used to delineate a region or set of region reporting units (e.x. HUC 8 watersheds). The polygon data can be in any format that `fiona` can read as vector data (see acceptable [`fiona` data formats](https://toblerity.org/fiona/manual.html#data-model)). The polygon data can then be used either in a web application for showing zones or regions in a map, or for calculating the initial conditions for a large scale raster dataset that would be too large to run spatially explicit within a reasonable time frame (see `calculate_initial_conditions`).

An example command looks as follows:

`python manage.py add_region <name> <file>`
* `name`: Name you want to identify with the region within LandscapeSim.
* `file`: Filename of the vector data file located within the `regions` directory. This directory should be located with a directory located at `<top-level-directory>/materials/regions`.

## [`calculate_initial_conditions`](https://github.com/consbio/landscapesim/blob/master/landscapesim/management/commands/calculate_initial_conditions.py)
This advanced command allows users to pre-calculate the initial conditions for a given library scenario by performing a zonal statistics analysis across a large geographic area. Users can specify which scenario in a given SyncroSim library they want to perform the analysis for.

**NOTE**: Currently, support is only enabled for SyncroSim libraries that have constructed a customized analysis process, defined within a given contributors module. See [Configuring Library Import Processes](example.com) for more information.

An example command looks as follows:

`python manage.py calculate_initial_conditions <library_name> <region_name> <scenario_name>`
* `library_name`: Name of the library that contains the scenario you want to run the calculation for.
* `region_name`: Name of the region that contains the reporting units you wish to calculation initial conditions within.
* `scenario_name`: Name of the scenario within the specified library to perform the analysis over.