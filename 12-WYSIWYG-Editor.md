Add in a more advanced editor. A WYSIWYG (What You See Is What You Get) editor will allow a user to format their notes.

## Install prereqs

Steps:

    $ pip install django-wysiwyg==0.7.0

## Download Javascript

Download the CKEditor downloaded from <http://download.cksource.com/CKEditor/CKEditor/CKEditor%204.4.7/ckeditor_4.4.7_basic.zip>

Unzip it into your static folder in a folder named `ckeditor`.

## Template changes

Download the new templates:

    cd note
    wget https://github.com/sixfeetup/ElevenNote/raw/master/templates-ch12.zip
    unzip templates-ch12.zip   # If prompted to replace, say (Y)es
    cd ..


## Update settings

In `elevennote/settings.py`:

    # Add this line to INSTALLED_APPS
    'django_wysiwyg',

    # And add this lines at the bottom
    DJANGO_WYSIWYG_FLAVOR = "ckeditor"
