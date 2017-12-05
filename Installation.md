# Dependencies
### Django + djangorestframework
LandscapeSim is a Django-based web API, utilizing large amounts of `djangorestframework` serializers, as well as a reverse-engineered deserialization process for transforming and casting LandscapeSim fields into SyncroSim fields.

### PostgreSQL + PostGIS
LandscapeSim utilizes a local installation of PostgreSQL + PostGIS for both hosting model run results as well as for creating and serving map services via [ncdjango](https://github.com/consbio/ncdjango).

### RabbitMQ + Celery
To perform model runs while also having the ability to serve map services, LandscapeSim employs the use of [Celery](http://www.celeryproject.org/) workers to offload process to other running Python processes. This requires the use of a message broker, such as [RabbitMQ](http://www.rabbitmq.com/), to pass along the information from the main Django process to the model run process that runs SyncroSim.

**NOTE**: Running LandscapeSim on Windows requires an older version of Celery. See [Running On Windows](https://github.com/consbio/landscapesim/wiki/Running-On-Windows#celery) for more details.

### wkhtmltopdf
This API also has various reporting capabilities. One of these is the ability to create a PDF report. LandscapeSim utilizes [wkhtmltopdf](https://wkhtmltopdf.org/) to generate PDFs. This feature is optional to install, though fortunately it is quite easy to install.

## Before installing LandscapeSim on your system

**System requirements:**
* 64-bit Python => 3.5.
* At least 8GB RAM, for geoprocessing.

**Ensure you have the following working dependencies running on your machine:**
1. Working installation of [PostgreSQL](https://www.postgresql.org/download/) w/ the [PostGIS](http://postgis.net/install/) spatial extensions installed, for serving map services.
2. Working installation of [Erlang](http://www.erlang.org/downloads) and [RabbitMQ](http://www.rabbitmq.com/#getstarted) for enabling modelling runs to be executed from the web application.
3. If you have not already installed SyncroSim, you will need to obtain a version of SyncroSim that is compatible with LandscapeSim and install it on your machine.
    * The currently compatible version is `1.0.24`.
        * Updating LandscapeSim to be current with the latest version of SyncroSim is an [active issue](https://github.com/consbio/landscapesim/issues/1).
    * The [Windows version](https://www.dropbox.com/s/11r4qyz7jo4nyb2/syncrosim-windows-1-0-24-x64.zip?dl=0) can be installed using the packaged installer that comes with SyncroSim.
    * The [Linux version](https://www.dropbox.com/s/fj0ldk7sx7ivwed/syncrosim-linux-1-0-24-x64.zip?dl=0) can simply be unpacked into an empty directory.
4. To enable PDF report generation, you will need to install `wkhtmltopdf`

# Install Instructions
1. Clone the repository to the desired location on your machine using `git`.

2. Open a command line/terminal in the directory where you downloaded LandscapeSim.

3. Install the code dependencies. Within the top-level directory (i.e. the same directory that contains `manage.py`), run `pip install -r requirements.txt`.
    * **NOTE**: LandscapeSim uses many geospatial libraries, the most notable of which are `rasterio` and `fiona`. On Windows, `pip` will not install these dependencies. You can install these dependencies by downloading a wheel from the [unofficial python wheels](www.lfd.uci.edu/~gohlke/pythonlibs/) for `rasterio` and `fiona`.
    * It is *highly* recommend to use a Python virtual environment to prevent library versioning conflicts.

4. Create a `custom.py` file within the `landscapesim_project/settings` directory. Within this file, set the following Django settings variables:
    * `STSIM_EXE_PATH`: The path to the SyncroSim executable, `SyncroSim.Console.exe`.
        * On Windows, this is typically located within `C:/Program Files/SyncroSim/1/`.
        * On Linux, this is located within the directory where you unpacked SyncroSim.
    * `STSIM_LIBRARY_DIRECTORY`: The path to where you will create/move SyncroSim library files (with extension `.ssim`). This is where LandscapeSim will look for information when importing, configuring and running models.
    * `STSIM_MULTIPLIER_DIR`: The path to where LandscapeSim will create spatial transition multipliers that are created in the browser application.
    * `DATASET_DOWNLOAD_DIR`: The path to where data downloads will be created and served from.
    * `NC_SERVICE_DATA_ROOT`: The path to where `ncdjango`, a web-mapping server component for LandscapeSim, will create netCDF files from which to serve web map services from.
    * `NC_TEMPORARY_FILE_LOCATION`: The path where `ncdjango` will create temporary files.

5. Create the PostgreSQL + PostGIS database.
    * If running on Windows:
        * Install [pgAdmin](https://www.pgadmin.org/). It will greatly simplify things. After installing pgAdmin, you can create a database user (e.x. named `landscapesim-user`) and a database (e.x. named `landscapesim`).
    * If running on Linux:
        * You can create a PostgreSQL database with PostGIS extensions by [following this tutorial here](http://www.gis-blog.com/how-to-install-postgis-2-3-on-ubuntu-16-04-lts/), substituting the database username and actual database name for names of your choosing (E.x. `landscapesim-user` for the username, `landscapesim` for the name of the actual database)

6. Create a `config.json` file within top-level directory. You will need to supply the following fields:
    * `amqp_username`: The username of the RabbitMQ user. The default is `guest`, and is usually sufficient for the majority of circumstances.
    * `amqp_password`: The password for the RabbitMQ user. The default is `guest`.
    * `django_secret_key`: The Django [secret key](https://docs.djangoproject.com/en/dev/ref/settings/#secret-key), for cryptographic signing. You can [create one here](https://www.miniwebtool.com/django-secret-key-generator/).
    * `db_name`: The name of the PostgreSQL database name.
    * `db_user`: The name of the PostgreSQL database user. This is the user that was created when you created the PostgreSQL database we will use.
    * `db_password`: The password to the PostgreSQL database specified in `db_name`.
    * `db_host`: The IP address of the database that is hosting the database. Usually we are running locally, so `127.0.0.1` is usually sufficient, though a database server would also be used.
    * `WKHTMLTOPDF_BIN`: The path to where the `wkhtmltopdf` executable is located.

7. Create the database tables and migrations. In the top-level directory:
    * Run `python manage.py makemigrations`. This performs any migrations that will need to be applied to the database.
    * Run `python manage.py migrate`. This will migrate and/or create all the LandscapeSim tables and perform any necessary migrations.

8. Test your installation by running `python manage.py runserver` from within the top-level directory of where you downloaded LandscapeSim.
    * A successful installation should show the following text:
    ```
    Django version 1.11.7, using settings 'landscapesim_project.settings'
    Starting development server at http://127.0.0.1:8000/
    Quit the server with CTRL-BREAK.
    ```
    * If you are running on windows, you may need to use the additional `--nothreading` command to prevent the server from crashing due to threading errors. See [Running On Windows](https://github.com/consbio/landscapesim/wiki/Running-On-Windows#django-ncdjango-and-netcdf-threading-issues) for details. The full command is `python manage.py runserver --nothreading`.

