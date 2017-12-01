# Data Synchronization
In order for LandscapeSim to ensure data persistence and provenance, we employ a synchronization approach that ensures that any information created by SyncroSim is captured, migrated, and persisted through the API. This allows model results to be persisted beyond the lifespan of a given SyncroSim library or if the underlying model is changed.

Because each library created by SyncroSim can involve plenty of external metadata or other descriptive information, LandscapeSim has various methods to allow customization of this process. By default, a configuration is used to map data types between LandscapeSim and SyncroSim, and this process can be altered to allow new information or alternative information to be injected into the LandscapeSim database, **without** altering the underlying data model or information stored within a SyncroSim library.

One a Library is registered with LandscapeSim, data syncronization from SyncroSim are handled by import processes. There are three (3) main levels at which data imports are handled:
* [`ProjectImporter`](https://github.com/consbio/landscapesim/blob/master/landscapesim/importers/project.py#L83): Responsible for importing all project-level information from a given library. This includes terminology, stratum and state class definitions, transition groups/types, and other information that applies across all scenarios involved with a given project.
* [`ScenarioImporter`](https://github.com/consbio/landscapesim/blob/master/landscapesim/importers/scenario.py#L118): Responsible for importing all scenario-level information from a library's project. This includes all initial conditions information (spatial and/or non-spatial distributions), transition probabilities, transition multipliers, state & transition attribute values, and various other data tables.
* [`ReportImporter`](https://github.com/consbio/landscapesim/blob/master/landscapesim/importers/report.py#L66): Responsible for importing all report information from a result scenario. This includes state class, transition, transition by state class, transition and state attribute reports.

# Customizing Imports
The easiest way to customize a SyncroSim library import is by entering as much information as possible within the library using SyncroSim itself. However, this is not always possible.

To customize how imports are performed at a library level, developers can extend the `landscapesim.contrib` module. This allows developers with customized information to extend LandscapeSim such that descriptive information can be represented correctly. See the [LANDFIRE](https://github.com/consbio/landscapesim/wiki/Configuring-LandscapeSim-Import-Processes#case-study-landfire) case study for an example of how to do this.

## Case Study: LANDFIRE
This library was created with a significant amount of external metadata that could be incorporated into the model database directly, and the spatial distribution for each model was not easily configurable from within SyncroSim. To solve this problem, we created a module within LandscapeSim to handle the import library import.