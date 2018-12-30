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
$ python manage.py startapp core
```
### How to forget changes?
One way is to [git reset](https://stackoverflow.com/questions/9529078/how-do-i-use-git-reset-hard-head-to-revert-to-a-previous-commit).

### How to ignore files that have been committed?
* Edit .gitignore
* git rm -r --cached . to remove files from git
* git add . to add files that are not ignored by new policy

### Login basics
https://wsvincent.com/django-user-authentication-tutorial-login-and-logout/

### What is csrf_token which prevents a XSS Attack?

### Why to use reverse_lazy instead of reverse?
form