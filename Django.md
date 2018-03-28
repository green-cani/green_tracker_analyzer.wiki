# Django

first of all refer to this [link](https://docs.djangoproject.com/en/2.0/)

## For this repo

This guide aims to guide through the correct installation process and
setup of this repository. This is not a guide on how to use or
configure Django. If you need more information, please, refer to the
[official documentation](https://docs.djangoproject.com/en/2.0/).
Watch carefully at the version number used (corner bottom-right).

### Clone and install dependencies locally

```
git clone git@github.com:green-cani/green_tracker_analyzer.git green_tracker_analyzer
cd green_tracker_analyzer
```

Create a Python3 virtual environment: I will use `python` referring
to `python3`. Check how your system calls Python3: it may be
`python3` (as in Ubuntu or Debian)

```
python -m venv venv       # to create
source venv/bin/activate  # to activate
```

Install pip dependencies (again, I will use `pip` but you may have
`pip3`)
```
pip install -r ./requirements.txt
```

### Start the server locally

To run the server locally run:
```
python manage.py runserver
```

For interactive shell run:
```
python manage.py shell
```

### Add an app and model
```
python manage.py startapp my_app
```

create `my_app/view.py` and `my_app/urls.py` as described
[here](https://docs.djangoproject.com/en/dev/intro/tutorial01/) for
apps and
[here](https://docs.djangoproject.com/en/dev/intro/tutorial02/)
for modules

### Manage migrations
Once a model is created you can store changes and new updates
as migrations. Every since a model is created or updated this
command has to be run to apply changes to the app.
```
python manage.py makemigrations my_app
```

To create the tables run
```
python manage.py migrate
```
and it's done. Look
[here](https://docs.djangoproject.com/en/dev/intro/tutorial02/)
for more