Custom web pages and functionality can be added to your Bride of Frankensystem projects by making use of Flask
Blueprints. The Flask documentation describes [Blueprints](https://flask.palletsprojects.com/en/1.1.x/tutorial/views/)
as a way to organize groups of related views and other code ("view" refers to the web page seen by end users).

The code you write for BOFS Blueprints are like any standard Flask Blueprint, with the exception that your files must
be structured in a specific way. BOFS Blueprints must be in their own directory inside of your project's `/app`
directory.

```python
/app/my_blueprint/__init__.py
/app/my_blueprint/models.py
/app/my_blueprint/views.py
```

* As with Python packages in general, `__init__.py` is a mandatory file to indicate that this is a Python package. It
  will typically be empty.
* The `models.py` is an optional file contains SQLAlchemy classes that represent any additional database tables you need
  for your project.
* The `views.py` is a mandatory file that contains you code for your custom Flask views (web pages).


Views
=====
Adding custom views to BOFS will require you to be familiar with Flask, a Python web framework. Views in Flask are made
up of three different components:

* HTML Templates, defined in HTML and the [Jinja2](https://palletsprojects.com/p/jinja/) templating system.
* Static files, such as images.
* Python code that defines Flask [routes](https://flask.palletsprojects.com/en/1.1.x/quickstart/#routing).

At a minimum, your blueprint requires a `views.py` file. This is where the specific Blueprint object is defined as well
as the routes.

Initial Steps
-------------
All blueprints require their own subdirectory inside `/app`. Inside that directory, at a minimum, you require a blank
`__init__.py` file and `view.py` file that create an instance of Flask's
[Blueprint](https://flask.palletsprojects.com/en/1.1.x/api/#blueprint-objects) class that has the same name as your
directory.

```python
from flask import Blueprint
my_blueprint = Blueprint('my_blueprint', __name__)
```

As mentioned, all Blueprints have their own templates and static files. If you do not specify any other parameters in
this class's constructor method, then templates must be stored in `/app/templates` and static files must be stored in
`/app/static`. From the perspective of making your Blueprints reusable this is undesirable. Therefore, you can add the
following parameters:

* `url_prefix`
* `template_folder`
* `static_folder`
* `static_url_path`

The recommended configuration is to set up your Blueprint with its own static and template folders:

```python
my_blueprint = Blueprint('my_blueprint', __name__,
                         static_url_path='/my_blueprint',
                         template_folder='templates',
                         static_folder='static')
```

If you want the URLs of your routes to be prefixed with something to make them unique, then you can also make use of
`url_prefix`.

```python
my_blueprint = Blueprint('my_blueprint', __name__,
                         url_prefix='/my_blueprint',
                         static_url_path='/my_blueprint',
                         template_folder='templates',
                         static_folder='static')
```

Routes
------
Routes are defined just like they are in a regular Flask application. This documentation will not go into detail
regarding how this usually works with Flask, except that routes are defined using the `@route` decorator. This decorator
requires at least one parameter: the url of the page. If this page is view-only (i.e., via a GET request), then the
remaining default parameters will be acceptable; if users can also POST form data to this page, then you need to add a
second parameter, `methods=['GET', 'POST']`.

In addition to the standard route decorator, you will probably want to use either the `@verify_correct_page` or
`@verify_session_valid` decorators on your route.

* `@verify_correct_page` will ensure that the user is on the correct page of `PAGE_LIST`, and redirect the user if they
aren't.

* `@verify_session_valid` simply checks that the user has the correct session values set and if not, redirects them to
the first page listed in `PAGE_LIST`.

**Examples**

```python
@my_blueprint.route("/example")
@verify_session_valid
@verify_correct_page
def example():
    # Do some stuff
    return render_template("example.html")
```

This route will be accessible at `http://<host>:<port>/example` (if you haven't set a `url_prefix`).

Templates
---------
Flask uses the Jinja 2 templating system. Refer to the [Jinja 2](https://jinja.palletsprojects.com/en/2.10.x/)
documentation for details. This documentation discusses only the minimum regarding how to use Jinja, as well as the
considerations that are unique to using BOFS.

### Rendering ###
Templates are rendered by returning `render_template(...)` in your route function.

### Theming ###
If you want your custom pages to look and feel like other pages in BOFS, you will want to extend the base
`template.html` file.

```jinja2
{% extends "template.html" %}
{% block head %}
{% endblock %}

{% block content %}
    ...
{% endblock %}
```

### Passing Variables to Templates ###
You can add keyword arguments to `render_template` to pass variables to your template.

From Python:
```python
@my_blueprint.route("/example")
@verify_session_valid
@verify_correct_page
def example():
    # Do some stuff
    has_done_stuff = True
    return render_template("example.html", has_done_stuff=has_done_stuff)
```

This can be printed out in your Jinja template using `{{ has_done_stuff }}`.

### BOFS-related Variables ###
These variables are available from templates without needing to be explicitly passed in.

* `session['participantID']` - Accessible on pages that verify_session_valid.
* `session['condition']` - Accessible on pages that verify_session_valid.
* `debug` - A boolean indicating whether the project is being run in debug mode.
* `config[...]` - Flask/BOFS configuration settings

### URLs and Static Files ###
Flask has the `url_for` function to generate URLs for routes and static files in your project. These are recommended
over hard-coding URLs.

* `{{ url_for('my_blueprint.example') }}`
  - Get the URL for the route in `my_blueprint` called example (based off of the
  function name).
* `{{ url_for('BOFS_static', filename='...') }}`
  - Get a static file with the specified `filename` that is in BOFS
  itself or in `/app/static`.
* `{{ url_for('my_blueprint.static', filename='...') }}`
  - Get a static file with the specified `filename` that is in
  the static folder specified in your Blueprint.

### Progressing in the Experiment ###

Independent of form submission or in Javascript, then redirect the user to `/redirect_next_page`.

If in Python code, then use `return redirect("/redirect_next_page")`. This might be used if you want to handle a form
in your route. For example:

```python
@my_blueprint.route("/example_with_form", methods=['GET', 'POST'])
@verify_correct_page
@verify_session_valid
def example_with_form():
    if request.method == 'POST':
        # ... do some things
        return redirect("/redirect_next_page")
    return render_template("example_with_form.html")
```

Models
======
To create new database tables, you should define models inside of the `models.py` file in your blueprint's directory.

The basic structure looks like this:

```python
def create(db):
    class MyModel(db.Model):
        __tablename__ = "my_model"

        # Define columns

    return MyModel
```

If you have multiple models, simply define many classes inside of the `create()` method and return a tuple. All that
means is you separate your classes by commas in your return statement.

    return ModelOne, ModelTwo, ModelThree

See the SQLAlchemy documentation on the
[declarative(http://docs.sqlalchemy.org/en/rel_1_0/orm/extensions/declarative/basic_use.html)] ORM extension to learn
about the various column types which are available. There are just two things to note:

* Instead of importing the specific SQLAlchemy models, just prefix things with db.
* Instead of inheriting from `Base`, where `Base = declarative_base()`, just use `db.Model`.


The Database
------------
Accessing the database can be done by importing the db object:

```python
from BOFS.globals import db
```

### Using Models

* The models are accessible through `db.ModelClassNameHere`.

### Queries

* Queries can be completed by using `db.session`. Refer to the SQLAlchemy documentation on
[using the session](http://docs.sqlalchemy.org/en/rel_0_9/orm/session.html).
* Running raw queries can be done with: `result = db.engine.execute("sql here")`

The recommended method is using `db.session`.

### Examples

Adding a new row to a table when you have a model defined named BejeweledStats:

```python
stat = db.BejeweledStats()
stat.timeCompleted = datetime.now()
stat.participantID = session['participantID']
stat.roundNum = request.form['roundNum']
stat.score = request.form['score']

db.session.add(stat)
db.session.commit()
```

Querying a participant and accessing the data for one of their questionnaires:

```python
participant = db.Participant.query.get(session['participantID'])
demographics = participant.questionnaire("Demographics")
```

Getting a list of all participants who have finished the study:

```python
participants = db.session.query(db.Participant).filter(db.Participant.finished == 0).all()
```

Loading Blueprints
==================
Blueprints will load automatically if they are placed in the correct directory.