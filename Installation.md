You can either test *labman_ud* on your local machine (to see if it works for you or to get a taste of the features it provides), or deploy it on a server to allow other people consult data about the outcomes of your research unit's work.

To give *labman_ud* a try, the recommended approach is to first install it on your local machine. *labman_ud* is developed in [django](https://www.djangoproject.com/), a python web framework with a huge community behind it. Should you have any prior experience with django, trying *labman_ud* should not be an issue.

## Download labman_ud

First, start by cloning the official repository, or download it in *.zip* version and extract it to your desired location.

## Isolate the environment

Once downloaded, create a virtual environment with [virtualenv](http://virtualenv.readthedocs.org), or with the extended tools of [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/). This way, we can isolate the environment for *labman_ud* without conflicting with the local libraries of our machines. When working on a virtual environment, its name is displayed between brackets at the beggining of the command line prompt.

## Dependencies installation

Move to the project's folder with the virtual environment active, in order to install the required libraries in their desired versions in this isolated system.

These libraries and their versions are detailed in the different files within the _requirements/_ folder at the root level:
- **base.txt**: The required libraries for an out-of-the-box deployment.
- **local.txt**: Libraries extending the default ones for local debugging purposes.
- **prod.txt**: Libraries extending the default ones for production environments.

The command to automatically install the dependencies is:

  `(virtualenv) ~/labman_ud > pip install -r requirements/[base|local|prod].txt`

Once done, move to `/labman_ud`'s folder, at the same level as the **manage.py** file. We will need to create the database schema to store all the information of our research unit. Configure your settings files accordingly, and execute `python manage.py syncdb --settings=labman_ud.settings.local`. You will be asked to create an admin account, so let's do it to access the administration panel.

Finally, run the server using `python manage.py runserver --settings=labman_ud.settings.local`, and **labman_ud** will be served at [localhost:8000](http://localhost:8000). You can access the administration panel on [localhost:8000/admin](http://localhost:8000/admin) and start filling some information into the models to try the whole system.

## Deploying to production

Either if you feel confident enough, or you are happy with the local deploy, you are wondering how **labman_ud** can be deployed to a real server.

There are tons of excellent websites describing how to deploy a django project on a real world production environment (even in the [official website](https://docs.djangoproject.com/en/dev/howto/deployment/wsgi/)). Particularly, we follow [Michał Karzyński's approach](http://michal.karzynski.pl/blog/2013/06/09/django-nginx-gunicorn-virtualenv-supervisor/) using this technological stack:
* **django**
* **gunicorn:** a python WSGI HTTP server for UNIX systems, which will serve the django application in production.
* **nginx:** a free, open-source, high-performance HTTP server and reverse proxy, to serve the static files.
* **pip:** a python package manager (to be used with virtualenv)
* **supervisord:** a client/server system to monitor and control processes on UNIX-like operating systems, allowing us to deploy new versions with a couple of commands.
* **virtualenv/virtualenvwrapper:** to create isolated python environments
* **PostgreSQL:** a powerful open-source database system.