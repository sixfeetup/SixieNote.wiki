Make your app:

    python manage.py startapp note

Modify models.py and admin.py to contain your first model.

note/models.py

`class Note(models.Model):`
    `title = models.CharField(max_length=200)`
    `body = models.TextField()`
    `pub_date = models.DateTimeField('date published')`

Apply changes to DB:

    python manage.py makemigrations note
    python manage.py migrate

You can now view this in the admin.