# Celery
Celery dropped support for Windows after version `3.1.25`. However, you can still install the last working version via `pip`:
```
pip install celery==3.1.25
```
In order to run Celery with this version of Django, you will need to install `django-celery`.
```
pip install django-celery==3.2.1
```
Once you have done that you will need to alter the `INSTALLED_APPS` list in `landscapesim_project/settings/base.py`. Check that `djcelery` is not commented and `django_celery_results` is commented.
```
INSTALLED_APPS = (
    'django.contrib.admin',
    ...
    'djcelery',                  # Celery backend for Windows
    #'django_celery_results',    # Celery backend for Linux
    ...
    'landscapesim',
)
```
# Django, `ncdjango`, and netCDF threading issues
The `netCDF4` library is a fantastic library for working with NetCDF data, and is a core dependency for the `ncdjango` map server, which LandscapeSim utilizes. However, due to how `netCDF4` accesses data on disk, it does not handle reading data from disk within multiple threads; further, Django runs in a multi-threaded environment (by default) for handling multiple server requests. This combination causes major headaches when trying to use `ncdjango` from a Windows installation.

Fortunately, there is a simple solution - run Django in a single thread!

When running the server, add the `--nothreading` argument at the end of the `manage.py runserver` command.
```
python manage.py runserver --nothreading
```