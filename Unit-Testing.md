# Unit Testing
***
To ensure the correctness, we wrote unit tests for our SQLAlchemy models. 

We have total of four models: Bills, legislators, contributors and contributions. 

## Testing Structure
***
We broke our tests up by the models. For each model, we ensured that it was readable:

### Bills
***
The model can filter the bills by number and prefix.

Since each bill can be differentiate by the prefix plus the number, we can use unit-test to make sure users getting the right information of the exact bill by passing in the number of the bill and the prefix of the bill.

A example of the unit test will be:

`
           
        def test_bill1(self):

               bill1 = query.filter_by(number=1, prefix = "House")

               assert bill1.Authors is "John Otto"

               assert bill1.sessionID is "84R"

               assert bill1.sessionYear is "2015"

               assert bill1.Sponsors is "Senator Jane Nelson"
`


### Legislators
***
The model can filter the Legislators by their names.

We can use unit-test to make sure the filter is working correctly by passing in the name of the legislator and assert if the information in return is correct.

### Contributors
***
The model can filter the Contributors by their names.

We can use unit-test to make sure the filter is working correctly by passing in the name of the contributor and assert if the information in return is correct.


### Contributions
***
The model can filter the Contributors by date, Contributor name with legislator name

We can use unit-test to make sure the filter is working correctly by passing in the name of the contributor, the date of the contribution and the legislator name then assert if the information in return is correct.

### Importance of the Unit Tests
***
These unit tests are very important because they help us ensure that the model framework is properly setup for use in this phase of production and throughout the future.
The unit tests can also make sure we have the database setting up correctly. By testing all the attributes of each of the models, we can ensure the front end and back end of the website page will be working correctly. 