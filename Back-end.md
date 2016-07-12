
# Back-end

We used the following tools for the back-end :

* Flask - Flask is a Python web framework that powers the web application.

* SQLAlchemy - SQLAlchemy is a Python Library created by Mike Bayer to provide a high-level, Pythonic (idiomatically Python) interface to relational databases such as Oracle, DB2, MySQL, PostgreSQL, and SQLite.

The pages we created are served by Digital Ocean using Flask to embed static content into html. SQLAlchemy was used to create a set of models, Bill, Legislator, Contributor, and Contributions to represent the data corresponding to the API and implement the desired one-to-many and many-to-many relationships.