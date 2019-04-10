# Testing
## Acceptance tests<br /> 
These tests are driven by a gherkin file and test user requirements.<br />
To run the tests<br />
`cd tests/acceptance`<br /> 
`behave`

to skip slow tests<br /> 
`behave --tags="not @slow"`

## Integration tests
These tests test resource availability and the combination of a number of modules.<br /> 
To run these tests<br /> 
`cd tests/integration`<br /> 
`python resource_l2.py`<br /> 
`python end2end.py`<br /> 

# Unit tests
Each set of unit tests provide test coverage for a single module.<br />
To run the unit tests<br /> 
`cd tests/unit`<br /> 
`python unit_test_mh.py`<br /> 
`python unit_test_mh_eg.py`<br /> 