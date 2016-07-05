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

A example of the unit-test for the bills will be:
           
        def test_bill1(self):

               bill1 = query.filter_by(number=1, prefix = "House")

               assert bill1.Authors is "John Otto"

               assert bill1.sessionID is "84R"

               assert bill1.sessionYear is "2015"

               assert bill1.Sponsors is "Senator Jane Nelson"

### Legislators
***
The model can filter the Legislators by their names.

We can use unit-test to make sure the filter is working correctly by passing in the name of the legislator and assert if the information in return is correct.

A example of the unit-test of the legislators will be:

        def test_legislators1(self):

            legis1 = query.filter_by(name = "John Otto")

            assert legis1.district is "18"

            assert legis1.party is "Republican"

            assert legis1.hometown is "Dayton, TX"

            assert legis1.bills is "House Bill 1, House Bill 15"

            assert legis1.contributors is "N/A"

### Contributors
***
The model can filter the Contributors by their names.

We can use unit-test to make sure the filter is working correctly by passing in the name of the contributor and assert if the information in return is correct.

A example of the unit-test of the Contributors will be:

        def test_contributors1(self):

            contributor1 = query.filter.by(name = "Border Health PAC")

            assert contributor1.type is "Entity"

            assert contributor1.website is "borderhealthpac.com"

            assert contributor1.contributors is "Walle: $5,000"

            assert contributor3.city is "McAllen, TX"

            assert contributor3.zipCode is "78504"

### Contributions
***
The model can filter the Contributors by date, Contributor name with legislator name

We can use unit-test to make sure the filter is working correctly by passing in the name of the contributor, the date of the contribution and the legislator name then assert if the information in return is correct.

A example of the unit-test of the Contributions will be:

         def test_contributions1(self):

            contribution1 = query.filter.by(contributor = "Border Health PAC", legislator = "Armando Walle", date = "8-17-2015")

            assert contribution1.amount is "$5,000"

### Importance of the Unit Tests
***
These unit tests are very important because they help us ensure that the model framework is properly setup for use in this phase of production and throughout the future.
The unit tests can also make sure we have the database setting up correctly. By testing all the attributes of each of the models, we can ensure the front end and back end of the website page will be working correctly. 