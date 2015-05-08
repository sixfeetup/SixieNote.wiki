Make the project:

    django-admin startproject elevennote

Create some initial tables:

    python manage.py migrate

Run the server:

    python manage.py runserver

And connect at http://localhost:8000/ to verify that everything is working.

Create a superuser:

    python manage.py createsuperuser
    ...
    python manage.py runserver

Connect to the admin at http://localhost:8000/admin and use your superuser credentials you just created.