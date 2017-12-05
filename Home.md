# **Setup**

What you need for a basic dev environment:

* Python 2.7.x or 3.4.x
* easy_install and Pip
* virtualenv
* Django
* Database (SQLite, MySQL, PostgreSQL, MongoDB, etc

# **Install Python**, Obvoiusly
Being a Python Web framework, Django requires Python. I'd recommend you install Python 3.x as this project run on 3.6.
Check what version of python you have installed by running:
`python3 -V` or `python -V` 
Get the latest version of Python at [https://www.python.org/downloads/ ](https://www.python.org/downloads/ ) or with your operating system’s package manager.

***
# **easy_install and pip**

Both easy_install and pip are Python Package Managers, which make it much easier to install and upgrade Python packages (and package dependencies).

To download easy_install, go to the [Python Package Index](https://pypi.python.org/pypi/setuptools) (PyPI). You need to download setuptools, which includes easy_install. Download the package egg (.egg), then install it directly from the file.

Pip, meanwhile, is a wrapper that relies on easy_install, so you must have easy_install setup and working first before you can install pip. Once easy_install is setup, run the following command to install pip:

`$ easy_install pip`

***
# **virtualenv**

It’s common practice to use a **virtualenv (virtual environment)** for your Python projects in order to create self-contained development environments (also called “**sandboxes**”). The goal of virtualenv is to prevent different versions of libraries/packages from messing with each other.

Think of virtualenv as a completely isolated container within your computer, where you can utilize any version of Python and install libraries/packages and it won’t affect anything outside that container. It’s like an isolated, soundproof room within your home where you can scream as loud as you want, about anything you want, and nobody else outside that room can hear it.

Install virtualenv with the following command:

`$ pip install virtualenv`

***

# **Remove any old versions of Django**

If you are upgrading your installation of Django from a previous version, you will need to uninstall the old Django version before installing the new version.

If you installed Django using `pip` or `easy_install` previously, installing with pip or easy_install again will automatically take care of the old version, so you don’t need to do it yourself.

If you previously installed Django using python setup.py install, uninstalling is as simple as deleting django directory from your Python site-packages. To find the directory you need to remove, you can run the following at your shell prompt (not the interactive Python prompt):
`$ python -c "import django; print(django.__path__)"`

***

# **Django 1.11.7**
Set up your development structure and activate your virtualenv:

`$ mkdir django15_project`

`$ cd django15_project`

`$ virtualenv env`

`$ source env/bin/activate`

intall django

`$ pip install django==1.11.7`

check versions by running:
`$ python`
`>>> import django`
`>>> django.get_version()`
`'1.11.7'`
`>>>`

# **Get your database running**

If you plan to use Django’s database API functionality, you’ll need to make sure a database server is running. Django supports many different database servers and is officially supported with PostgreSQL, MySQL, Oracle and SQLite.

If you are developing a simple project or something you don’t plan to deploy in a production environment, SQLite is generally the simplest option as it doesn’t require running a separate server. However, SQLite has many differences from other databases, so if you are working on something substantial, it’s recommended to develop with the same database as you plan on using in production.

In addition to the officially supported databases, there are backends provided by 3rd parties that allow you to use other databases with Django.

In addition to a database backend, you’ll need to make sure your Python database bindings are installed.

* If you’re using PostgreSQL, you’ll need the `psycopg2` package. Refer to the PostgreSQL notes for further details.
* If you’re using MySQL, you’ll need a DB API driver like `mysqlclient`. See notes for the MySQL backend for details.
* If you’re using SQLite you might want to read the SQLite backend notes.
* If you’re using Oracle, you’ll need a copy of cx_Oracle
***
, but please read the notes for the Oracle backend for details regarding supported versions of both Oracle and cx_Oracle.
* If you’re using an unofficial 3rd party backend, please consult the documentation provided for any additional requirements.
* If you plan to use Django’s manage.py migrate command to automatically create database tables for your models (after first installing Django and creating a project), you’ll need to ensure that Django has permission to create and alter tables in the database you’re using; if you plan to manually create the tables, you can simply grant Django SELECT, INSERT, UPDATE and DELETE permissions. After creating a database user with these permissions, you’ll specify the details in your project’s settings file, see DATABASES for details.

If you’re using Django’s testing framework to test database queries, Django will need permission to create a test database.


