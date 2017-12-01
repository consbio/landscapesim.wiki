# Data Synchronization
In order for LandscapeSim to ensure data persistence and provenance, we employ a synchronization approach that ensures that any information created by SyncroSim is captured, migrated, and persisted through the API. This allows model results to be persisted beyond the lifespan of a given SyncroSim library or if the underlying model is changed.

Because each library created by SyncroSim can involve plenty of external metadata or other descriptive information, LandscapeSim has various methods to allow customization of this process. By default, a configuration is used to map data types between LandscapeSim and SyncroSim, and this process can be altered to allow new information or alternative information to be injected into the LandscapeSim database, **without** altering the underlying data model or information stored within a SyncroSim library.

# Customizing Imports
The easiest way to customize a SyncroSim library import is by entering as much information as possible within the library using SyncroSim itself. However, this is not always possible.