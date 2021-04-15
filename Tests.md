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

# run all tests from test_example.py module
pytest tests/test_example.py

# run a specific test from the test_example.py module
pytest tests/test_example.py::TestClassExample::test_method_example

# print test executing times
pytest --durations=0

# print stdout in tests (disable all capturing)
pytest -s
```