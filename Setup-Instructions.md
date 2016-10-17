_Note: These may be incomplete, esp. at the step of moving cloned files to your Django env.
To build the calveng.io development environment:

1. Install python (the latest revision of version 3). [Download Python](https://www.python.org/downloads/)

1. Install pip
  1. [Download get-pip.py](https://bootstrap.pypa.io/get-pip.py)
  1. ``` python get-pip.py ```

1. Install  virtualenv ``` pip install virtualenv ```

1. Create and activate a virtualenv project called calveng.
  1. [cd](https://en.wikipedia.org/wiki/Cd_(command)) to the dir where you want to store the project files/dev env
  1. run the command:
```virtualenv -p path/to/the/latest/python/executable/python3.5 calveng```
  1. cd into calveng
  1. activate the calveng virtualenv project
    1. On Linux (bash): ``` source bin/activate ```
    1. On Windows (cmd): ``` Scripts/activate ```

1. Install django.
``` pip install django ``` Note on virtualenv: django is only installed to your activated virtualenv, not globally on the drive.

1. Create a new django project (while still in the newly created calveng virtualenv)
  1. cd into the calveng/bin directory
  1. enter the command
```django-admin.py startproject calveng_io```
  1. cd into the newly created Django project directory
```cd calveng_io```

1. Add a new app for the calveng.io blog with the command
```python manage.py startapp blog```


1. Install git if you don't already have it installed. [Download Git](https://git-scm.com/downloads)

1. Clone the git repo  ``` git clone https://github.com/shrprgrmr/calveng ```

1. Install the dependencies available via pip using the requirements.txt file from the repo: 
```pip install -r requirements.txt```

1. Move the blog app files into the virtualenv and django project where applicable