## First
1. Make sure Python3 is installed.
2. Install pip
3. Install virtualenv
4. Install git

### Install virtualenv
```pip install virtualenv```
### Make environment
```virtualenv -p python3 venv```
### Activate
**Linux**:
```source venv/bin/activate```

**Windows**:
```venv\Script\activate```
### Deactivate
If you want to get out of virtual environment.
```(venv) $ deactivate```

_additional:_ you can config ~/.bashrc to keep it working every time you open new terminal

### Clone Project
```shell
(venv) $ git clone https://github.com/kritsana-chaikaew/human-for-hire.git
(venv) $ cd human-for-hire/
```

### Install Requirements Packages
create requirements.txt
```text
dj-database-url==0.4.2
Django==1.11.4
gunicorn==19.7.1
psycopg2==2.7.3
whitenoise==3.3.0
```
```shell
(venv) $ pip install -r requirements.txt
```

