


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
8. **Install Python components:**

    * 



4.   lthe EC2 instance via AWS Console (cm4.large should do for now), following this if need be.
Minimum requirements:
2 CPU
8 GB RAM (4 GB for testing)
25 GB SSD storage
100GB Block Storage (added in 100GB Blocks)
Install PostgreSQL and PostGIS on the server (or rather, upgrade the existing psql to 9.6, may need to ‘purge’ the 9.5 instance)
http://www.gis-blog.com/how-to-install-postgis-2-3-on-ubuntu-16-04-lts/
Install erlang
https://www.erlang.org/downloads
sudo apt-get install erlang
Install RabbitMQ (i.e. the message broker)
https://www.rabbitmq.com/install-debian.html
echo 'deb http://www.rabbitmq.com/debian/ testing main' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install rabbitmq-server
Server starts automatically
Erlang install may not be necessary, but it’s probably fine to do it beforehand
Install Mono (see instructions below for handling that install)
http://www.mono-project.com/download/#download-lin
Use the `mono-devel` and `mono-complete` to install all assemblies.
Unpack the binary distribution ofl SyncroSim from the binary distribution we currently have available, installing into /home/ubuntu/stsim/syncrosim
Distro - https://www.dropbox.com/s/fj0ldk7sx7ivwed/syncrosim-linux-1-0-24-x64.zip?dl=0
Create a Python 3.5 virtual environment, and clone the assets for landscapesim - https://github.com/consbio/landscapesim/
Create the virtual environment at /home/ubuntu/venv
Clone https://github.com/consbio/landscapesim/ into /home/ubuntu/landscapesim
‘Rasterio’ will likely be one of the most difficult to install properly, so let’s get this right
In the virtual environment, since we’re probably only going to host this one app on this server, it is likely okay to use system python3 packages (i.e. sudo apt-get install python3-gdal, python3-pyproj), so that we can get things rolling along easier
In the `pyvenv.cfg`, set include-system-site-packages = true
See this dockerfile for some help in installing the complex geospatial stuff (except for gdal, just install python3-gdal)
We have to make a ‘slight’ change to how the filenames are ordered
Go to the clover site package
After line 87, add `filenames.sort()` and save the file.
An issue has been submitted to attempt to address this - https://github.com/consbio/clover/issues/50
Setup nginx with gunicorn reverse proxy
https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04
Skip to Create a Gunicorn systemd Service File
Add the celery systemd configuration and reload the daemon:
http://docs.celeryproject.org/en/latest/userguide/daemonizing.html#usage-systemd
Consider using supervisor in a future deployment.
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
