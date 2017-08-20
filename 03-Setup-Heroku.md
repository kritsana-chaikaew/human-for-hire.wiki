## Requirements
* [Create-App](https://github.com/kritsana-chaikaew/human-for-hire/wiki/Create-App)

### Install Heroku
**Linux**
```shell
$ wget -qO- https://cli-assets.heroku.com/install-ubuntu.sh | sh
```
**Windows**
Download and run the Windows installer [32-bit](https://cli-assets.heroku.com/branches/v6/heroku-windows-386.exe) [64-bit](https://cli-assets.heroku.com/branches/v6/heroku-windows-amd64.exe)

### Login Heroku
```shell
(venv) $ heroku login
(venv) $ heroku apps:create humanforhire --buildpack heroku/python
```

### Add Git Remote (if not exist)
```shell
(venv) $ git remote add heroku https://git.heroku.com/humanforhire.git
```

### Edit Procfile
**Linux**: (Procfile)
```text
web: gunicorn humanforhire.wsgi --log-file -
```
**Windows**: (Procfile.windows)
```text
web: python manage.py runserver 0.0.0.0:5000
```

### Config setting.py
view git diff

```shell
(venv) $ mkdir -p humanforhire/static
(venv) $ touch humanforhire/static/human.txt
(venv) $ mkdir -p hello/static
(venv) $ touch hello/static/dummy.txt
```

### Test Locally
**Linux**:
```shell
(venv) $ heroku local
```
**Windows**:
```shell
heroku local web -f Procfile.windows
```
check [127.0.0.1:5000](127.0.0.1:5000)

### Deploy
```shell
(venv) $ git push heroku setup-heroku:master
```

### Test Remotely 
```shell
(venv) $ heroku open
```
