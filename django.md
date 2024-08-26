# create django project

```sh
$ mkdir my_project
$ cd my_project
$ python3 -m venv .venv
$ source .venv/bin/activate
$ python -m pip install -U pip wheel
$ pip install django djangorestframework
$ django-admin startproject my_project .
$ python manage.py startapp app
$ python manage.py makemigrations
$ python manage.py migrate
$ python manage.py runserver
```