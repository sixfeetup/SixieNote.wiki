We changed the index page so that it only lists a user's own notes.  But the details page has no protection to stop people from viewing other people's notes.  Try viewing a different user's note.

We will modify the detail to return a 403 code if a user tries to view someone else's note.

If you are not familiar with HTTP status codes, [read about them here](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes).

Modify `note/views.py`:

    from django.core.exceptions import PermissionDenied

    ...

    # In NoteDetail class, override the get() method to raise an
    # error if the user tries to view another user's note.

    def get(self, request, *args, **kwargs):
        self.object = self.get_object()

        if self.object.owner != self.request.user:
            raise PermissionDenied

        context = self.get_context_data(object=self.object)
        return self.render_to_response(context)
