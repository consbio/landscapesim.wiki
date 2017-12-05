# Installation
This is a full guide for setting up an AWS Ubuntu instance with LandscapeSim.
1. **Launch an Ubuntu 16.04 AMI with the AWS EC2 Console:**
    * Selecting a compute-optimized instance is preferable, as SyncroSim is a CPU-bound application.
    * Minimum requirements:
        * 8GB Ram
        * 200GB Storage
        * 2 CPUs, though 4 or more is preferred.
2. **Login to the instance with your preferred SSH client (i.e. [PuTTY](http://www.putty.org/) on Windows):**
3. **Install PostgreSQL & PostGIS, and create the database user with spatial extensions:**
    * Download and install PostgreSQL version 9.6
    ```
    sudo add-apt-repository "deb http://apt.postgresql.org/pub/repos/apt xenial-pgdg main"
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
    sudo apt update
    sudo apt install postgresql-9.6 postgresql-contrib-9.6
    psql --version
    ```
    * Create the PostgreSQL user
    ```
    sudo -u postgres createuser -P landscapesim-db-user
    ```
    * Create the LandscapeSim database.
    ```
    sudo -u postgres createdb -O landscapesim-db-user landscapesim
    ```
    * You will be asked to supply a password. **Remember this password**.
    * Test if the database works correctly
    ```
    psql -h localhost -U landscapesim-db-user landscapesim
    
    # Expected output should look like this
     psql (9.6.2)
     SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-AES256-GCM-SHA384, bits: 256, compression: off)
     Type "help" for help.

    landscapesim=>
    ```
    * Exit psql
    ```
    \q
    ```
    * Install PostGIS
    ```
    sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable
    sudo apt update
    sudo apt install postgis postgresql-9.6-postgis-2.3
    ```
    * Now add the PostGIS extensions to your database
    ```
    sudo -u postgres psql -C "CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" landscapesim
    ```
4. **Install Erlang (for running RabbitMQ):**
    * `sudo apt-get install erlang`
5. **Install RabbitMQ (the message broker):**
    ```
    echo 'deb http://www.rabbitmq.com/debian/ testing main' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
    wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install rabbitmq-server
    ```
    * An older version typically comes shipped with the AWS Ubuntu AMI, but it's usually best to update it to the latest.
    * The RabbitMQ server starts automatically
6. **Install [Mono](http://www.mono-project.com/download/#download-lin):**
    * Add the Mono repository to the system
    ```
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
    echo "deb http://download.mono-project.com/repo/ubuntu xenial main" | sudo tee /etc/apt/sources.list.d/mono-official.list
    sudo apt-get update
    ```
    * Now install Mono; It may take a while
    ```
    sudo apt-get install mono-devel mono-complete
    ```
    * Mono is used to run SyncroSim as if it were running under .NET on Windows. Since we are not on Windows, we must run with this implementation of the .NET framework.
7. **Download and unpack SyncroSim:**
    * Download the currently supported version - [syncrosim-linux-1-0-24-x64.zip](https://s3-us-west-2.amazonaws.com/landscapesim/syncrosim-linux-1-0-24-x64.zip)
    * Unzip it into the current user's directory (e.x. `/home/ubuntu/syncrosim/`).
    * **Remember the full path to the SyncroSim executable**. It will be included in the top-level directory of where you unpack the zipped file, and is named `SyncroSim.Console.exe`.
8. **Install LandscapeSim dependencies:**
    * Install GDAL and pyproj bindings: `sudo apt-get install python3-gdal, python3-pyproj`.
    * Create a virtual environment in the user's home directory
    ```
    # Go to user's home directory
    cd ~

    # Create the virtual environment
    python3 -m venv

    # Enter the new directory
    cd venv
    ```
    * Edit `~/venv/pyvenv.cfg` such that `include-system-site-packages = true`.
    * Now install the underlying geospatial libraries we will need:
    ```
    apt-get update && apt-get -yq install libhdf5-dev libnetcdf-dev libyaml-dev cython3
    ```
9. **Activate the python virtual environment**:
    ```
    source ~/venv/bin/activate
    ```
9. **Now install LandscapeSim**:
    * Download the source code and install all dependencies.
    ```
    # Go to the home directory
    cd ~
    
    # Install landscapesim at /home/<user>/landscapesim (i.e. ~/landscapesim)
    git clone https://github.com/consbio/landscapesim.git

    # Enter the new directory
    cd landscapesim

    # Install the Python dependencies
    pip install -r requirements.txt
    ```
10. Create a `custom.py` file within the `landscapesim_project/settings` directory. Within this file, set the following Django settings variables:
    * `STSIM_EXE_PATH`: The path to the SyncroSim executable, `SyncroSim.Console.exe`.
        * On Windows, this is typically located within `C:/Program Files/SyncroSim/1/`.
        * On Linux, this is located within the directory where you unpacked SyncroSim.
    * `STSIM_LIBRARY_DIRECTORY`: The path to where you will create/move SyncroSim library files (with extension `.ssim`). This is where LandscapeSim will look for information when importing, configuring and running models.
    * `STSIM_MULTIPLIER_DIR`: The path to where LandscapeSim will create spatial transition multipliers that are created in the browser application.
    * `DATASET_DOWNLOAD_DIR`: The path to where data downloads will be created and served from.
    * `NC_SERVICE_DATA_ROOT`: The path to where `ncdjango`, a web-mapping server component for LandscapeSim, will create netCDF files from which to serve web map services from.
    * `NC_TEMPORARY_FILE_LOCATION`: The path where `ncdjango` will create temporary files.
11. Create a `config.json` file in the top directory. You will need to supply the following fields:
    * `amqp_username`: The username of the RabbitMQ user. The default is guest, and is usually sufficient for the majority of circumstances.
    * `amqp_password`: The password for the RabbitMQ user. The default is guest.
    * `django_secret_key`: The Django secret key, for cryptographic signing. You can create one here.
    * `db_name`: The name of the PostgreSQL database name.
    * `db_user`: The name of the PostgreSQL database user. This is the user that was created when you created the PostgreSQL database we will use.
    * `db_password`: The password to the PostgreSQL database specified in db_name.
    * `db_host`: The IP address of the database that is hosting the database. Usually we are running locally, so 127.0.0.1 is usually sufficient, though a database server would also be used.
    * `WKHTMLTOPDF_BIN`: The path to where the wkhtmltopdf executable is located.
12. Create the database tables and migrations. In the top-level directory:
    * Run `python manage.py makemigrations`. This performs any migrations that will need to be applied to the database.
    * Run `python manage.py migrate`. This will migrate and/or create all the LandscapeSim tables and perform any necessary migrations.

13. Test your installation by running `python manage.py runserver` from within the top-level directory of where you downloaded LandscapeSim.
    * A successful installation should show the following text:
    ```
    Django version 1.11.7, using settings 'landscapesim_project.settings'
    Starting development server at http://127.0.0.1:8000/
    Quit the server with CTRL-BREAK.
    ```

    
   
Define the EnvironmentFile at  /home/ubuntu/celery

CELERY_NODE="w1"

# Path to celery binary
CELERY_BIN="/home/ubuntu/venv/bin/celery"

# App instance to use
CELERY_APP="landscapesim_project"

# Extra command-line arguments to the worker
# We only allow 1 thread and 1 child per thread (i.e. a queue)
CELERY_OPTS="--concurrency=1 --maxtasksperchild=1"

# PID, LOG and loglevel
CELERY_PID_FILE="/home/ubuntu/celery-w1.pid"
CELERY_LOG_FILE="/home/ubuntu/celery-w1.log"
CELERY_LOG_LEVEL="info"

Define the systemd celery.service at /etc/systemd/system/celery.service


[Unit]
Description=Celery Service
After=network.target

[Service]
Type=forking
User=ubuntu
Group=www-data
EnvironmentFile=/home/ubuntu/celery
WorkingDirectory=/home/ubuntu/landscapesim
ExecStart=/bin/sh -c '${CELERY_BIN} multi start ${CELERY_NODE} \
    -A ${CELERY_APP} --pidfile=${CELERY_PID_FILE} --logfile=${CELERY_LOG_FILE} \
    --loglevel=${CELERY_LOG_LEVEL} ${CELERY_OPTS}'
ExecStop=/bin/sh -c '${CELERY_BIN} multi stopwait ${CELERY_NODE} \
    --pidfile=${CELERY_PID_FILE}'
ExecReload=/bin/sh -c '${CELERY_BIN} multi restart ${CELERY_NODE} \
    -A ${CELERY_APP} --pidfile=${CELERY_PID_FILE} --logfile=${CELERY_LOG_FILE} \
    --loglevel=${CELERY_LOG_LEVEL} ${CELERY_OPTS}'

[Install]
WantedBy=multi-user.target

Reload systemd’s daemon to start celery - sudo systemctl daemon-reload
Add the SSL certificate when you’re all done and tested
Follow this tutorial to setup the SSL certificate with nginx- https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04
May need to edit/add a security group in AWS console - https://medium.freecodecamp.org/going-https-on-amazon-ec2-ubuntu-14-04-with-lets-encrypt-certbot-on-nginx-696770649e76
Congrats! You survived a LandscapeSim deployment!
Download wkthmltopdf
wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.4/wkhtmltox-0.12.4_linux-generic-amd64.tar.xz
tar -xf wkhtmltox-0.12.4_linux-generic-amd64.tar.xz
rm wkhtmltox-0.12.4_linux-generic-amd64.tar.xz



** WHENEVER YOU MAKE A CHANGE TO A .service or a configuration, call `sudo systemctl daemon-reload`.
