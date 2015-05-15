## Mixin

Did you notice the code repetition in `get` and `post` in `NoteUpdate` in the last chapter?  That's a good candidate to move to a mixin.

Add a new method to `NoteMixin`:

    def check_user_or_403(self, user):
        """ Issue a 403 if the current user is no the same as the `user` param. """
        if self.request.user != user:
            raise PermissionDenied

Modify your existing views to call this instead of raising a PermissionDenied themselves.

## New view

Make a new CBV for deleting a note.  Notice how it re-uses the `check_user_or_403` method we just put in the mixin to make sure a note can only be created by its own owner.

    class NoteDelete(LoginRequiredMixin, NoteMixin, DeleteView):
        model = Note
        success_url = reverse_lazy('note:index')
     
        def post(self, request, *args, **kwargs):
            self.object = self.get_object()
            self.check_user_or_403(self.object.owner)
            return super(NoteDelete, self).post(request, *args, **kwargs)

Make sure to add a new URL for this view in `urls.py`.


## Template

Add some code to your template `note/templates/note/form.html`:

       {% if object %}
         <form action="{% url 'note:delete' object.pk %}" method="post" id="delete-note-form">
            {% csrf_token %}
            <a class="btn btn-default" id="delete-note">
             <span class="glyphicon glyphicon-trash" aria-hidden="true"></span>
           </a>
         </form>
       {% endif %}
