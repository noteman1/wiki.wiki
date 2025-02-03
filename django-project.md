# pyenv

```sh
$ pyenv install --list
$ pyenv install 3.11.9
$ pyenv versions
$ pyenv global 3.11.9
$ python --version
$ pyenv local 3.12.0
```
# create a project

```sh
$ mkdir mydjango
$ cd mydjango
$ pyenv local 3.11.9
$ python --version
$ python -m venv venv
$ source ./venv/bin/activate
$ python -m pip install "django~=4.2.0"
$ python -m django startproject mysite .
$ django-admin startproject mysite .
$ python manage.py migrate
$ python manage.py createsuperuser
$ python manage.py runserver
```

# .gitignore
```
.idea
venv
db.sqlite3
__pycache__
/staticfiles
/mediafiles
.DS_Store
```