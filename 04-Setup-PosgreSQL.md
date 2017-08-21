## Requirements
* [Setup-Heroku](https://github.com/kritsana-chaikaew/human-for-hire/wiki/03-Setup-Heroku)
* [install postgresql](https://devcenter.heroku.com/articles/heroku-postgresql#set-up-postgres-on-windows)

## Create Model
hello/models.py
```python
class Person(models.Model):
    first_name = models.CharField(max_length=30)
    last_name = models.CharField(max_length=30)

    GENDER_CHOICES = (
        ('M', 'male'),
        ('F', 'Female'),
    )

    gender = models.CharField(max_length=1, choices=GENDER_CHOICES)
    
    def __str__(self):
        return u'%s %s %s' % (self.first_name, self.last_name, self.gender)
```

## Add Database View
hello/views.py
```python
...
def db(request):
    person = Person()
    person_info = Person.objects.all()

    return render(request, 'db.html', {'person_info': person_info})
```
## Create db.html
hello/template/db.html
```html
<html>
<ul>
    {% for info in person_info %}
        <li>{{info}}</li>
    {% endfor %}
</ul>
</html>
```
## Add Database Url
hello/urls.py
```python
...
urlpatterns = [
    url(r'^$', views.hello),
    url(r'^db', views.db),
]
```
## Commit & Deploy
```shell 
(venv) $ git add .
(venv) $ git commit -m "add Person model"
(venv) $ git push heroku master
```
## Make Migration (for the first time)
```shell
(venv) $ heroku run python manage.py mkmigrations
```
## Create Table
```shell
heroku run python manage.py migrate
```

The table will be created automatically in format \<app name\>_\<model name\>.
In this case "hello_person" table will be created.

## Connect Database From Local
We need to set DATABASE_URL variable

**Linux**:
``` export DATABASE_URL=$(heroku config:get DATABASE_URL -a humanforhire)```

**Windows**:

run

C:\>heroku config:get DATABASE_URL -a humanforhire

_long_text_output_

C:\>SET DATABASE_URL=_long_text_output_

Connected to remote database now.