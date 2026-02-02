# Installing Django
## Creating new virtual env

```bash
python3 -m venv myvenv
```
## activating venv
```bash
source myvenv/bin/activate
```
## installing latest pip
```bash
(myvenv) ~$ python -m pip install --upgrade pip
```
## creating `requirements.txt`

to store all the necessary dependencies when installing new packages. Inside **requirements.txt** type: 

```
Django~=5.1.2
```

## install the dependencies

```bash
pip install -r requirements.txt
```
## create a project

```bash
django-admin startproject mysite .
```

## adding `STATIC_ROOT` and modifying `ALLOWED_HOSTS` in `mysite/settings.py`

```python
STATIC_ROOT = BASE_DIR / 'static'
ALLOWED_HOSTS = ['localhost', '127.0.0.1', '.pythonanywhere.com']
```
## migrating database and start web server

> make sure to install `dotenv` python package load the env variables. FOr this demo, `sqlite` will be used for database. 

```bash
python3 manage.py migrate
python3 manage.py runserver 0.0.0.0:8080
```
# Django models
django models can be described as an object **properties** and **attribute**. To create an application from stratch, type:

```bash
python3 manage.py startapp blog
```

in the **root** directory project to create a new application named `blog`. For every `application` being created, we need to tell django project to use the app under `mysite/settings.py` by just **adding** the name of the application folder we just created before. just like this snippet below: 

```python

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'blog', # add this 
]
```
each Django models being **added**, it will be save into the database to **restructure** the field format. After we define the **model**, we can add it into our **database** by following this `bash` command: 

```bash
$ python manage.py makemigrations blog
```

the **migration** file will be in `blog/migrations/0001_initial.py` for us to be added in the **database**. here is how the output looks like in the **terminal:** 

```bash
Migrations for 'blog':
  blog/migrations/0001_initial.py
    + Create model Post
```

To **save it** inside our database, type: 

```bash
python3 manage.py migrate blog 
``` 

output should look like this in the **bash terminal**

```bash
Operations to perform:
  Apply all migrations: blog
Running migrations:
  Applying blog.0001_initial... OK
```

# Django admin 

Django admin is a page dedicated for **superuser** to manage transactional data such as reading, updatind, or deleting data. To access **django admin** page, we need to go to `http://127.0.0.1:8080/admin/` and create `**superuser**` by typing this into the `bash terminal` in order to access the the login page:

```bash
python manage.py createsuperuser
```

example bash output:

```bash
Username (leave blank to use 'howard'): howard
Email address: howard@student.umn.ac.id
Password: 
Password (again): 
Superuser created successfully.
```

# Deploy!

Please refer to the official documentation for further explanation about deploying a webiste using **django** tech stack <a href="https://tutorial.djangogirls.org/en/deploy/">here.</a>

## Core explanation

This tutorial uses `pythonAnywhere` for hosting and to make it possible, we need to publish our code base into github so that `pythonAnywhere` can use our repository to host the **platform**. After creating an account in `pythonAnywhere`, you need to direct yourself into the terminal console for setting up the server. in the terminal from `pythonAnywhere`, type this into the terminal for installinf `pythonAnywhere` and using the project from out **github repository.** like this: 

```bash
# add the requires dependency
pip3.10 install --user pythonanywhere
# adjusting console from `pythonAnywhere` with github
pa_autoconfigure_django.py --python=3.10 https://github.com/<your-github-username>/my-first-blog.git
# enable the virtual environment
workon howardumn.pythonanywhere.com
# install missing dependencies
pip install python-dotenv
# update `requirements.txt`
pip freeze > requirements.txt
# Run migrations
python manage.py migrate
# Create superuser
python manage.py createsuperuser
```
# Managing `urls` in **Django**. 
in `mysite` project folder, under `mysite/urls.py`, include all the path from the `blog` application folder by adding this: 

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('blog.urls')),
]
```
This `inline` code **here**: 

```python
path('', include('blog.urls'))
```
is **responsible** for adding the necessary path and views under the `blog` folder in `blog/urls.py`.

Under `blog/urls.py`, **manage route** for views:  
```python
from django.urls import path
from . import views

urlPatterns = [
    path('', views.post_list, name='post_list'),
]
```









