Our UI is a bit clunky.  We'll improve it over the next two chapters.

1. Change the index page so that clicking the note name instead takes you to the edit form.
2. Also, display the note body on the index page.

There is more than one way to accomplish this.  Here is one:

    <p>
       <a href="{% url 'note:update' note.id %}">{{ note.title }}</a><br />
       {{ note.body | safe }}
    </p>
    <hr />

Note that this means the detail page is no longer needed.  We'll remove it in a future chapter.