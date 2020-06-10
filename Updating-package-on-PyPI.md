1. Update the version in setup.py
2. Run from the same directory of setup.py: `python setup.py sdist bdist_wheel`, which will create new distribution files in the directory `/dist`
3. Upload onto PyPI using `python -m twine upload dist/pytpt-(new version)*`

See also: https://packaging.python.org/tutorials/packaging-projects/