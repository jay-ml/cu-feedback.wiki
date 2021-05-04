## Unit-Test

#### Front-End Unit-Testing using Jest:
In this project, the testing of HTML and vanilla JS is developed with Jest and @testing-library/dom.

Follow the steps to run the tests:
> yarn install (or npm install) to install dependencies <br>
> yarn test (or npm test) to run the tests

The tests provide adequate code coverage. The test suite and test cases have been created to test the rendering of a heading element, title, google sign-in wrapper, login components of the Cu-Feedback homepage. The project currently contains 4 tests at the end of the iteration where all the tests pass. 

#### Back-end Unit-Testing for Data Analysis:
The tests are presents in DataAnalysis/test_data_analysis.py [Line 11]. This test checks the compute_sentiment() function.

#### Back-end Unit-Testing for Data Persistence:
This test checks the database connection. It is present in DataPersistence/test_db.py

## Integration-Test
The tests are presents in DataAnalysis/test_data_analysis.py [Line 50]. This checks whether read_data and populate_dictionary modules are integrated correctly.

## Acceptance-Test
The tests are presents in DataAnalysis/test_data_analysis.py [Line 17]. This checks whether various different modules are working properly in unison.

## Test-Doubles
The tests are presents in DataAnalysis/test_data_analysis.py [Line 30]. In this test we are mocking the read_data() function present in the data_analysis module