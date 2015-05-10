## Static files

The app now allows users to login but there is no way to register a new user (except by creating one in the admin).  Add in a page to allow users to register.

First, we'll download [Bootstrap](http://getbootstrap.com/).  We will use Bootstrap's CSS to make our pages nicer looking.  Make a new directory for our "static" content (static = javascript, CSS, and images)

    mkdir static
    cd static
    wget https://github.com/twbs/bootstrap/releases/download/v3.3.4/bootstrap-3.3.4-dist.zip
    unzip bootstrap-3.3.4-dist.zip
    mv bootstrap-3.3.4-dist bootstrap
    cd ..

Django has a [system to serve static files](https://docs.djangoproject.com/en/1.8/howto/static-files/) , modify elevennote/settings.py and add these lines at the bottom:

    STATICFILES_DIRS = (
        os.path.join(BASE_DIR, "static"),
    )
    

## Templates

Next, grab some pre-made templates:

    cd note
    wget https://github.com/sixfeetup/ElevenNote/raw/master/templates-ch06.zip
    unzip templates-ch6.zip   # If prompted to replace, say (Y)es
    cd ..

## Views and URLs

Make a new allows a new user to register, and then logs them in.  This is an example of a class-based view (CBV) which we will discuss more in Chapter 8.

      from django.contrib.auth import authenticate, login
      from django.contrib.auth.forms import UserCreationForm
      from django.views.generic import FormView

      class RegisterView(FormView):
         template_name = 'registration/register.html'
         form_class = UserCreationForm
         success_url='/'

         def form_valid(self, form):
            #save the new user first
            form.save()
            #get the username and password
            username = self.request.POST['username']
            password = self.request.POST['password1']
            #authenticate user then login
            user = authenticate(username=username, password=password)
            login(self.request, user)
            return super(RegisterView, self).form_valid(form)

Modify our root urls file (`elevennote/urls.py`) to include our new auth views:

    from django.core.urlresolvers import reverse_lazy
    from note.auth_views import RegisterView
    
    ...

    # Inside urlpatterns replace the existing logout line with:
    url(r'^accounts/logout/$', auth_views.logout, {"next_page" : reverse_lazy('login')}, name='logout'),
    
    # And add a new line for our registration view
    url('^register/', RegisterView.as_view(), name='register'),


Lastly, one more setting at the bottom of `elevennote/settings.py` to tell Django where to redirect to when a user successfully logs in.

    # On successful login, redirect to this URL
    LOGIN_REDIRECT_URL = '/'