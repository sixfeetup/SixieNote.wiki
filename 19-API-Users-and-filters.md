Our API can return lists of notes and details about them, but it's not easy to search it currently.  We can add in filtering with just a few lines of code.

We'll also add in users at the same time, and then this type of filtering will work (swap `[USERNAME]` with `scot` or whatever user you have defined):

<http://localhost:8000/api/v1/note/?format=json&owner__username=[USERNAME]>

You can also now see users info at:

Schema: <http://localhost:8000/api/v1/user/schema/?format=json> 

List: <http://localhost:8000/api/v1/user/?format=json>

Note how we restricted some user fields. We don't want to make the users emails (and other fields) publicly accessible.