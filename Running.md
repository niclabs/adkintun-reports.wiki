The application must be run on a uwsgi instance, you also need to spawn a mule:
```
$ uwsgi --socket 0.0.0.0:8000 --processes $(nproc) -w app:application --mule
```
If you want to generate reports out of schedule you can run either of the following commands:
```
$ python manage.py generate_reports -m <month> -y <year>
$ python manage.py generate_and_import_reports -m <month> -y <year>
```

**Remember to edit the config file!**