## Documentation
* pytest package: https://docs.pytest.org/en/latest/
* how to work with fixtures: https://docs.pytest.org/en/latest/fixture.html#fixtures
* skip tests (useful while the developement): http://doc.pytest.org/en/latest/skipping.html
* run the tests for different python versions: https://pypi.org/project/tox/
* good practices: https://docs.pytest.org/en/latest/goodpractices.html#use-tox

## Useful commands
```
# run all tests
pytest

# run all tests + set state space dimension
pytest --dim-state-space 1000

# run all tests from test_tpt.py module
pytest tests/test_tpt.py

# run a specific test from the test_tpt.py module
pytest tests/test_tpt.py::TestStationary::test_current
```