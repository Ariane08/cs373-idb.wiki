# Unit Testing

To ensure correctness, we wrote unit tests for our SQLAlchemy models. To do this, we used Python's unittest module. Users of the database will only be able to read data from it, and will not be able to change the data. Also, the Pokemon data will rarely change, so we primarily test reading from our database.

