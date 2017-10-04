Before testing you need 2 postgres databases, you must fill the class TestConfig in the config module with the required information.

Unit tests can be found on the tests module, you can run them individually:
```
$ python -m unittest tests/<a_test_module>.py
```

Or use the following to run all of them:
```
$ python manage.py test
```