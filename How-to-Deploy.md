We assume that the server user is set up based on the previous wiki page.

## Step One: Update Packages
```
$ sudo apt-get update
$ sudo apt-get upgrade
```

## Step Two: Install and Create Virtualenv
```
$ sudo apt-get install python-virtualenv
$ export LC_ALL="en_US.UTF-8"
$ export LC_CTYPE="en_US.UTF-8"
$ sudo dpkg-reconfigure locales
$ virtualenv ~/bidiloenv -p python3
```

## Step Four: Install NGINX
```
$ sudo apt-get install nginx
```

## Step Five: Install and Configure PostgreSQL
```
$ sudo apt-get install libpq-dev python3-dev
$ sudo apt-get install postgresql postgresql-contrib

$ sudo -u postgres psql
postgres=# CREATE DATABASE bidilo;
postgres=# CREATE USER bidilouser WITH PASSWORD 'bidilopass';
postgres=# ALTER ROLE bidilouser SET client_encoding TO 'utf8';
postgres=# ALTER ROLE bidilouser SET default_transaction_isolation TO 'read committed';
postgres=# ALTER ROLE bidilouser SET timezone TO 'Asia/Tehran';
postgres=# GRANT ALL PRIVILEGES ON DATABASE bidilo TO bidilouser;
postgres=# \q
```

## Change Django Configurations
The requirements should now be composed of these files:
```
requirements/
    base.py
    development.py
    production.py
```
The we add `gunicorn` and `psycopg2-binary` to the production requirements.

We then add the following at the end of `settings.py`:
```python
try:
    from .local_settings import *
except ImportError:
    pass
```
And in last, we create a `local_settings.py` for the project:
```python
SECRET_KEY = 'i#%ew3j&g9fg*p++n$5=f*=ko)2=2=m-e)(7fl@pjg$c=wb=w%'

DEBUG = False

ALLOWED_HOSTS = ['IP']

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'bidilo',
        'USER': 'bidilouser',
        'PASSWORD': 'password',
        'HOST': 'localhost',
        'PORT': '',
    }
}
```
Now we are ready to clone the project:
```bash
$ git clone https://github.com/kgolezardi/SAD-Project.git
$ source ~/bidiloenv/bin/activate
$ cd SAD-Project/bidilo
$ pip install -r requirements/production.txt
$ # Change local settings
$ ./manage.py collectstatic
$ ./manage.py migrate
$ ./manage.py createsuperuser
$ sudo ufw allow 8123
$ # We can now test the server with django runserver or gunicorn
```

## Creating systemd Socket and Service Files for Gunicorn
