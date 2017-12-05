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
This library was created with a significant amount of external metadata that provides descriptive names and a coloring scheme. However, the product does not have this information stored as part of the model database. To import this metadata into LandscapeSim, we create a subclass of the `ProjectImporter` class that includes the names and colors for each vegetation type.

Further, the spatial distribution for each state and transition model (derived from the LANDFIRE Biophysical Settings (BpS) and Succession Classes (SCLASS) layers) were not easily configurable from within SyncroSim. To solve this problem, we utilize LandscapeSim's regional support for calculating initial conditions across a set of shared reporting units. This results in implementing a `get_initial_conditions` function that calculates the initial conditions within a given reporting unit for all the models that are present within that reporting unit.


### Implementation
The [`landfire`](https://github.com/consbio/landscapesim/blob/master/landscapesim/contrib/landfire.py) module can be viewed within this repository. We give an overview of the implementation below.

To import the LANDFIRE model database into LandscapeSim, we supply the following values:
* `LIBRARY_NAME`): The (string) name of the library which this module will handle. This is the name that is provided when registering a SyncroSim library via the [`add_library`](https://github.com/consbio/landscapesim/wiki/Adding-STSim-Libraries#add_library) utility.
* `PROJECT_IMPORTER_CLASS`: A subclass of `ProjectImporter` that customizes how project-level info will be imported.
    * **NOTE** Creating this class requires knowing how to fit the Python pieces together. Here is a small step-by-step look at how we do this for LANDFIRE:
    * Import the following built-in modules:
    ```
    import csv
    import json
    import os
    ````
    * Import Django's settings module:
    ```
    from django.conf import settings
    ```
    * Import landscapesim components to customize the project import
    ```
    # The base ProjectImporter class
    from landscapesim.importers import ProjectImporter

    # The STRATUM import configuration
    from landscapesim.importers.project import STRATUM
    ```
    * Create mappings between different metadata CSV files
    ```
    # Data file paths
    LANDFIRE_DIR   = os.path.join(settings.BASE_DIR, 'materials', 'landfire')
    BPS_TIF        = os.path.join(LANDFIRE_DIR, 'LANDFIRE_130BPS.tif')
    SCLASS_TIF     = os.path.join(LANDFIRE_DIR, 'LANDFIRE_130SCLASS.tif')
    BPS_FILE       = os.path.join(LANDFIRE_DIR, 'US_130_BPS.csv')
    SCLASS_FILE    = os.path.join(LANDFIRE_DIR, 'US_130_SCLASS.csv')
    BPS_SC_FILE    = os.path.join(LANDFIRE_DIR, 'LANDFIRE_BPS_SCLASS_mapping.csv')
    SCLASS_ID_FILE = os.path.join(LANDFIRE_DIR, 'LANDFIRE_STSIM_SCLASS_ID_mapping.csv')

    # A small utility function for creating a mapping between two columns in a metadata (CSV) file.
    def create_mapping(path, src, dest, key_type=None) -> dict:
        """ Create a dictionary between two attributes within a CSV file. """
        
        if key_type is None:
            key_type = int

        with open(path, 'r') as f:
            reader = csv.DictReader(f)
            raw_data = [r for r in reader]
            mapping = {key_type(row[src]): row[dest] for row in raw_data}
        return mapping

    # Create various key-value dictionaries
    BPS_MAPPING = create_mapping(BPS_FILE, 'VALUE', 'BPS_MODEL')
    BPS_NAMES = create_mapping(BPS_FILE, 'VALUE', 'BPS_NAME')
    SCLASS_MAPPING= create_mapping(SCLASS_FILE, 'Value', 'Label')
    SCLASS_A_MAPPING = create_mapping(BPS_SC_FILE, 'code', 'A')
    SCLASS_B_MAPPING = create_mapping(BPS_SC_FILE, 'code', 'B')
    SCLASS_C_MAPPING = create_mapping(BPS_SC_FILE, 'code', 'C')
    SCLASS_D_MAPPING = create_mapping(BPS_SC_FILE, 'code', 'D')
    SCLASS_E_MAPPING = create_mapping(BPS_SC_FILE, 'code', 'E')
    SCLASS_ID_MAPPING = create_mapping(SCLASS_ID_FILE, 'Name', 'ID', str)
    SCLASS_ALL_MAPPINGS = (
        ('A', SCLASS_A_MAPPING),
        ('B', SCLASS_B_MAPPING),
        ('C', SCLASS_C_MAPPING),
        ('D', SCLASS_D_MAPPING),
        ('E', SCLASS_E_MAPPING)
    )

    # Build a color description mapping
    R = create_mapping(BPS_FILE, 'VALUE', 'R')
    G = create_mapping(BPS_FILE, 'VALUE', 'G')
    B = create_mapping(BPS_FILE, 'VALUE', 'B')
    BPS_COLORS = {k: '255,{},{},{}'.format(R[k], G[k], B[k]) for k in BPS_MAPPING}
    ```
    * Implement the custom `ProjectImporter` class
    ```
    class LandfireProjectImporter(ProjectImporter):
        """ A custom Project importer that uses more descriptive names than those stored in the SyncroSim database. """

        def _extract_sheet_alternative_names_and_colors(
            self,
            sheet_config,
            map_key,
            name_mapping,
            color_mapping
            ):
            """
            Custom definitions based on external CSV mappings for a given value.
            """
            sheet_name, model, sheet_map, type_map = sheet_config
            self.console.export_sheet(sheet_name, self.temp_file, **self.sheet_kwargs)
            with open(self.temp_file, 'r') as sheet:
                reader = csv.DictReader(sheet)
                data = [r for r in reader]
                for row in data:
                    mapped_row = self.map_row(row, sheet_map, type_map)
                    row_id = mapped_row[map_key]
                    descriptive_name = name_mapping[row_id]
                    color = color_mapping[row_id]
                    mapped_row['description'] = descriptive_name
                    mapped_row['color'] = color
                    instance_data = {**self.import_kwargs, **mapped_row}
                    model.objects.create(**instance_data)
            print("Imported {} (with customized LANDFIRE descriptions)".format(sheet_name))
            self._cleanup_temp_file()
        
        def import_stratum(self):
            self._extract_sheet_alternative_names_and_colors(STRATUM, 'stratum_id', BPS_NAMES, BPS_COLORS)
    ```
    * Register the importer class so that LandscapeSim can utilize it
    ```
    PROJECT_IMPORTER_CLASS = LandfireProjectImporter
    ```

* `get_initial_conditions`: A function that takes two arguments and returns a list of data used to generate many rows of initial conditions, created using the `landscapesim.models.InitialConditionsNonSpatialDistribution` class. Each of the function arguments are derived from [Django's Model API](https://docs.djangoproject.com/en/1.11/topics/db/models/):
    * `scenario`: A `landscapesim.models.Scenario` object. This object contains all the information regarding a Scenario, with foreign key relationships to it's corresponding Project. This also allows LandscapeSim to associate how stratum and state classes should be connected in the database with respect to this Scenario.
    * `reporting_unit`: A `landscapesim.models.ReportingUnit` object. It contains information regarding the vector data stored in the LandscapeSim database, and has a foreign key relationship with the Region it belongs to. The reporting unit is then used as a way to query the `InitialConditionsNonSpatialDistributions` table for the appropriate initial conditions for a given Scenario.
    * Import the necessary data models to do appropriate look-ups against the LandscapeSim database:
    ```
    from landscapesim.models import Stratum, StateClass
    ```

    * Now create the function to compute initial conditions across the region for a given scenario
    ```
    def get_initial_conditions(scenario, reporting_unit):
    """ Retreive the initial conditions from a given reporting unit. """
        feature = dict(
            geometry=json.loads(reporting_unit.polygon.json),
            type='Feature',
            properties={}
        )

        # Collect zonal stats from rasters
        bps_stats, bps_raster = zonal_stats(feature, BPS_TIF)
        sclass_stats, sclass_raster = zonal_stats(feature, SCLASS_TIF)

        # The count of the area that *is not* masked, i.e. the count within the reporting unit
        count = bps_raster.count()

        # Yield each set of initial conditions
        for value in bps_stats:
            if value in BPS_MAPPING:

                # If the raster value is not found, skip it
                try:
                    bps_model_code = int(BPS_MAPPING[value])
                except ValueError:
                    continue

                stratum = Stratum.objects.filter(name=BPS_MAPPING[value], project=scenario.project)

                # Not all BpS vegetation types have a STM model. Since we can't model them, we skip them.
                if not stratum:
                    continue
                stratum = stratum.first()

                stateclass_names = []
                for sclass_type, lookup in SCLASS_ALL_MAPPINGS:
                    if bps_model_code in lookup:
                        name = lookup[bps_model_code]
                        if name:
                            stateclass_names.append((sclass_type, name))

                sclass_locations = sclass_raster[numpy.where(bps_raster == value)]
                sclass_keys_found, sclass_counts = numpy.unique(sclass_locations, return_counts=True)
                for i, name_tuple in enumerate(stateclass_names):
                    name, stateclass = name_tuple
                    if i not in sclass_keys_found:
                        relative_amount = 0.0
                    else:
                        sclass_idx = list(sclass_keys_found).index(i)
                        relative_amount = sclass_counts[sclass_idx] / count * 100.0     # Percent of the state class over the total number of cells
                    stateclass = StateClass.objects.filter(name=stateclass, project=scenario.project).first()

                    yield {
                        'scenario': scenario,
                        'relative_amount': relative_amount,
                        'stratum': stratum,
                        'stateclass': stateclass,
                        'reporting_unit': reporting_unit
                    }

```
