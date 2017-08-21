## Requirements
* [Setup-Environment](https://github.com/kritsana-chaikaew/human-for-hire/wiki/Setup-Environment)

## Checkout New Branch (if not exist)
```shell
(venv) $ git checkout -b create-app
```
## Create Simple Hello App
```shell
(venv) $ django-admin startapp hello
```
## Add App To Project
humanforhire/settings.py
```python
...
# Application Definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'hello',
]
```
## Edit Url
humanforhire/urls.py
```python
from django.conf.urls import url, include
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'', include('hello.urls')),
]
```

hello/urls.py
```python
from django.conf.urls import url
from . import views
import django.contrib.auth.views

urlpatterns = [
    url(r'^$', views.hello),
]
```
## Create View
hello/views.py
```python
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.shortcuts import render

# Create your views here.
def hello(request):
    return render(request,'hello.html',{})
```
## Create hello.html
```shell
(venv) $ mkdir -p hello/templates

edit hello/templates/hello.html
```html
<h1>Hello</h1>
```

## Run Server
```shell
(venv) $ python manage.py runserver
```