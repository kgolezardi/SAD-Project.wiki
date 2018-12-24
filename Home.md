Welcome to the SAD-Project wiki!

# Bidilo
First, we need a virtual environment! We used [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/) to make one with the following commands:
```
$ pip install virtualenvwrapper
$ export WORKON_HOME=~/Envs
$ mkdir -p $WORKON_HOME
$ source /usr/local/bin/virtualenvwrapper.sh
$ mkvirtualenv bidilo -p python3
```

We should add Django to requirements, but for now:
```
$ pip install django
```

```
$ django-admin startproject mysite
$ python manage.py runserver
```
