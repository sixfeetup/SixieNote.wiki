The admin panel is nice, but it is not intended for end-users.  As the name implies, it is an administrator's view.  In order to make custom pages to display your notes you need to create views.

## Root URL file

First, in your root URLs file - `elevennote/urls.py` - make an entry so that all URLs prefixed with /notes will get redirected to our app.

    url(r'^notes/', include('note.urls', namespace="note")),

## Note URL file

Now create a URLs file for your app (note: different than the one above!  Note the path) at `note/urls.py`.  

    from django.conf.urls import url
     
    from . import views
    
    urlpatterns = [
        url(r'^$', views.index, name='index'),
        url(r'^(?P<note_id>[0-9]+)/$', views.detail, name='detail'),
    ]

The top level URL file will redirect to the note URL file whenever the URL begins with `notes/`.

## Views

Now replace the content of note/views.py to make your first two new views.

    from django.shortcuts import get_object_or_404, render
    from django.http import HttpResponse
    
    from .models import Note
    
    
    def index(request):
        latest_note_list = Note.objects.order_by('-pub_date')[:5]
        context = {
            'latest_note_list': latest_note_list,
        }
        return render(request, 'note/index.html', context)
     
     def detail(request, note_id):
         note = get_object_or_404(Note, pk=note_id)
         return render(request, 'note/detail.html', {'note': note})

The `index` view will return a list of notes.  It currently returns the 5 newest notes, but play around with this and try returning different numbers, or sorting differently.  (E.g. can you return the oldest 3 notes instead of the newest 5?  What about sorting by the title instead?)

The `detail` view will return the details for a single note.  `pk` stands for "primary key".  Each note will have a unique number and this is referred to as its `pk`.

## Templates

Notice the html files we are referring to?  Those are called "templates" and we will need to create those or you will get an error that the template does not exist.  For now we'll just create really basic templates and we will improve them later.

First run:

    mkdir -p note/templates/note

Then add in `note/templates/note/index.html`

    {% if latest_note_list %}
       <ul>
       {% for note in latest_note_list %}
         <li><a href="{% url 'note:detail' note.id %}">{{ note.title }}</a></li>
       {% endfor %}
       </ul>
    {% else %}
      <p>No notes are available.</p>
    {% endif %}

And `note/templates/note/detail.html`

    <h1>{{ note.title }}</h1>
    <p>{{ note.body }}</p>

## Test

Now check out your work at <http://localhost:8000/notes/>.  You defined this in the top level URLs file, remember?.  

Did you go to <http://localhost:8000/> and get an error?  (If not, try it out.)  That's not ideal, right?  We'll learn how to fix that in the next chapter.