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

## adding `STATIC_ROOT` and modifying `ALLOWED_HOSTS`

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





