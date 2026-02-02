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


