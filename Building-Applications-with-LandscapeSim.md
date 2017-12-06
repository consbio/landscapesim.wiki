# Introduction
LandscapeSim utilizes a browsable API, powered by [Django REST Framework](django-rest-framework.org) that allows developers to easily connect and build applications utilizing State & Transition Simulation models. Not only can custom user interfaces be built to interface with the API, including the one shipped with LandscapeSim, viewable at [landscapesim.org](https://landscapesim.org), but applications can submit model run configurations to the application and **run SyncroSim from the browser**.

# Using the Web API
The [API root](https://landscapesim.org/api/) includes links to all the different data endpoints available with LandscapeSim. These include, but are not limited to the following:
```
{
    "libraries": "https://landscapesim.org/api/libraries/",
    "projects": "https://landscapesim.org/api/projects/",
    "strata": "https://landscapesim.org/api/strata/",
    "stateclasses": "https://landscapesim.org/api/stateclasses/",
    "transition-types": "https://landscapesim.org/api/transition-types/",
    "scenarios": "https://landscapesim.org/api/scenarios/",
    "transitions": "https://landscapesim.org/api/transitions/",
    "deterministic-transitions": "https://landscapesim.org/api/deterministic-transitions/",
    "initial-conditions-non-spatial-distributions": "https://landscapesim.org/api/initial-conditions-non-spatial-distributions/",
    "stateclass-summaries": "https://landscapesim.org/api/stateclass-summaries/",
    "regions": "https://landscapesim.org/api/regions/",
    "reporting-units": "https://landscapesim.org/api/reporting-units/"
}
```
From within a JavaScript application, a developer can make Ajax requests to the different endpoints, and receive data connected to the underlying server.

## Obtaining a scenario configuration
Within an application, using LandscapeSim, you can obtain the current list of libraries as follows. We assume we have a function `get` that sends an HTTP GET request to the server, and in a callback function we have the corresponding data.

```
var libraries = [];
get("/api/libraries/").then(function(data) {
    var libraries = data.result;
})
```
The `libraries` variable now contains a list of each available library. Each library object will look something like this:
```
{
    "id": 1,
    "name": "Castle Creek",
    "projects": [
        "https://landscapesim.org/api/projects/1/"
    ]
}
```
We see that this library has one project, which may (or may not) contain multiple scenarios. We also see that the data contained in the `projects` list is a list of URLs. This means that we can make another request, using that url directly.
```
// Get the URL for the first project in the first library.
var projects = libraries[0].projects
var projectURL = projects[0]

// Retrieve that project's data
get(projectURL).then(function(data) {
    var projectData = data;
})
```
Now we have some project data, which looks something like this:
```
{
    "id": 1,
    "scenarios": [
        "https://landscapesim.org/api/scenarios/1/",
        "https://landscapesim.org/api/scenarios/2/",
        "https://landscapesim.org/api/scenarios/6/",
        "https://landscapesim.org/api/scenarios/10/",
        "https://landscapesim.org/api/scenarios/12/"
    ],
    "name": "Castle Creek",
    "pid": 2,
    "library": 1
}
```
We see that this project contains 5 scenarios! Let's get some data about the first scenario in that project.
```
// Get the first scenario url
var scenarioURL = projectData.scenarios[0];
get(scenarioURL).then(function(data) {
    var scenarioData = data;
})
```
Now we have some **basic** information about the scenario. It looks like this:
```
{
    "id": 1,
    "project": "https://landscapesim.org/api/projects/1/",
    "name": "Spatial - Current Management",
    "is_result": false,
    "sid": 210,
    "parent": null
}
```
We see we have a backwards link to the project we were just working with, as well as the name of the scenario, it's scenario ID number (i.e. the scenario number you would see within SyncroSim), as well as whether it is a result scenario or not.

While this is good, we have yet to see any related data to this scenario. To get this data, we must access configuration URL for this scenario, which are located at `/api/scenarios/<id>/config`. Here we show how to get this data.
```
var scenarioConfigURL = scenarioURL + 'config';
get(scenarioConfigURL).then(function(config) {
    var scenarioConfiguration = config;
})
```
## Connecting scenario configuration values with project definitions
Now we have a wealth of information contained within this configuration, including `run_control`, `initial_conditions_nonspatial_distributions`, and many other pieces of information.

```
{
    "run_control": {
        "id": 1,
        "min_iteration": 1,
        "max_iteration": 1,
        "min_timestep": 0,
        "max_timestep": 5,
        "is_spatial": true
    },
    ...
    "initial_conditions_nonspatial_distributions": [
        {
            "id": 64,
            "age_min": -1,
            "age_max": -1,
            "relative_amount": 0.1177,
            "stratum": 7,
            "secondary_stratum": null,
            "stateclass": 17
        },
        {
            "id": 63,
            "age_min": -1,
            "age_max": -1,
            "relative_amount": 0.4326,
            "stratum": 7,
            "secondary_stratum": null,
            "stateclass": 12
        },
        ...
    },
    ...
}
```
Now we have some real numbers to play with. However, some of the values seem like the should have defined names associated with them. To get these names, we must obtain the project's definitions configuration.
```
var projectDefinitionsUrl = projectURL + 'definitions'
get(projectDefinitionsUrl).then(function(definitions)) {
    var projectDefinitions = definitions;
}
```
The `projectDefinitions` object now has all the descriptive information for the given project, including the names of strata and state classes:
```
{
    "terminology": {
        "id": 1,
        "amount_label": "Area",
        "amount_units": "Acres",
        "state_label_x": "Cover Type",
        "state_label_y": "Structural Stage",
        "primary_stratum_label": "Vegetation Type",
        "secondary_stratum_label": "Planning Zone",
        "timestep_units": "Timestep",
        "project": 1
    },
    "stateclasses": [
        {
            "id": 17,
            "stateclass_id": 34010,
            "name": "Young:Open Canopy",
            "color": "255,128,255,128",
            "description": "",
            "state_label_x": "Young",
            "state_label_y": "Open Canopy",
            "project": 1
        },
        ...
    ],
    "strata": [
        {
            "id": 7,
            "stratum_id": 8,
            "name": "Wyoming and Basin Big Sagebrush Upland",
            "color": "255,235,230,37",
            "description": "",
            "project": 1
        },
        ...
    ],
    ...
}
```
Now we can link a specific initial distribution value with the name of its stratum and stateclass:
```
var initialCondition = scenarioConfiguration.initial_conditions_nonspatial_distributions[0];
var stratum = projectDefinitions.strata.find(function(x) {return x.id == initialCondition.stratum;});
var stateclass = projectDefinitions.stateclasses.find(function(x) {return x.id == initialCondition.stateclass;});
```
# Accessing map services
For scenarios that import spatial data, map services are automatically created for them. You can access the map services by obtaining a scenario configuration and using the values contained within its `scenario_input_services` property.
```
"scenario_input_services": {
    "stratum": "/maps/tiles/216c4747-6347-4412-af9c-fab1338bba2e/{z}/{x}/{y}.png",
    "stateclass": "/maps/tiles/c2837dd8-535f-4bff-9ed5-72453bb56cc5/{z}/{x}/{y}.png",
}
```
These URLs can then be used within a [Leaflet](leafletjs.com) or Google Maps viewer. [landscapesim.org](https://landscapesim.org) utilizes Leaflet as it's map viewer.
# Submitting Model Runs
The web API has the ability to submit model runs for SyncroSim to process. To submit a model run with updated initial condition values, you can modify any of the scenario configuration values with new values, and LandscapeSim will validate and process the request.

Assuming we have a `post` function that accepts the url and the new scenario configuration, we can do something like the following:
```
// Define some logic to update a configuration somehow
var updateConfiguration = function(config) { /* updates the configuration */ };

// Obtain the new configuration
var newConfiguration = updateConfiguration(scenarioConfiguration);

post('/api/jobs/run-model/', newConfiguration).then(function(response) {

    // Here we could poll against the response's result
    var status = response.status;

    if (status === 'running') console.log('Running!')
    ...
})
```
