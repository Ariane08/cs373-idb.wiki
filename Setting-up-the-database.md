##Pre-requisites

It is extremely important to install the versions of Postgresql and SQLAlchemy to fit the version of python you prefer to use. Many of the tools only support Python 3.3+, so do not use Python 3.2 unless you want to run into errors. If you have multiple versions of python on your machine, it might be useful to create a virtualenv specific to whichever version you prefer. For example, in order to create a virtualenv called myenv with python3 located under /usr/bin/python3, the command to use would be:
```
source -p py3env/bin/activate myenv 
```
Run these commands to ensure you have the right version of Flask, as well as the right python dev-package.
```
sudo apt-get install libpq-dev python3-dev
sudo pip3 install flask
```
To install SQLAlchemy:
```
pip3 install Flask-SQLAlchemy
```

## Database Setup

We used Postgresql for our database. To set up the database on the digital Ocean server you first need to install postgresql using the command: 

    sudo apt-get install postgresql

The next step is to connect as the Postgres user and change the postgres user password:

    sudo -u postgres psql postgres

    \password <password>
You may even want to create a new user that matches your OS user name. For example, if you were logged in as root, you would create a new user in postgresql named root: 
```
useradd root
```
and later, change its password:
```
\passwd root
```

Quit out of postgresql:
`
    \q
`  