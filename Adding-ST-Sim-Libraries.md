# Adding a library
LandscapeSim has a few utilities for allowing new ST-Sim libraries, created using [SyncroSim](http://syncrosim.com), to be imported into the tool. These utilities are written using [Django's management commands](https://docs.djangoproject.com/en/1.11/howto/custom-management-commands/), which allows for simple utility scripts to be created for running new tasks and manipulating data creation/manipulation from Python.

The main utilities available are as follows:
## [`add_library`](https://github.com/consbio/landscapesim/blob/master/landscapesim/management/commands/add_library.py)
This is the main utility command for importing a ST-Sim library/database into LandscapeSim. It combs through the majority of the database and captures a snapshot of the library configuration, allowing it to be both served up to other applications as a REST endpoint, as well as provide a way to create other scenarios with similar combinations and configurations, while maintaining the original structure of the database file.

An example command looks like the following:
```
(landsim-env) C:\Users\taylor.mutch\Documents\landscapesim>python manage.py add_library "Castle Creek" LandscapeSimulatorCastleCreek.ssim
```
* The first parameter is the name you want to give the library within LandscapeSim.
* The second parameter is the name of the SyncroSim database file (i.e. with extension `.ssim`) located within the `STSIM_LIBRARY_DIRECTORY` specified within `landscapesim_project/settings/custom.py`. See the [installation](https://github.com/consbio/landscapesim/wiki/Installation#install-instructions) instructions for more information on how this is set up.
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
