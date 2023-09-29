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

See Flask's API documentation for [url_for](https://flask.palletsprojects.com/en/1.1.x/api/#flask.url_for).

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

Models (Database Tables)
========================
In BOFS, models are defined using SQLAlchemy's ORM (although there is nothing preventing you from accessing a database
directly from your Python code). New database tables should be define inside of your Blueprint's `models.py` file.

Defining Tables
---------------
Inside of `models.py` you define a single function called `create` that takes in the current Flask-SQLAlchemy `db`
variable as a parameter and returns one or more classes.
```python
def create(db):
    class MyModel(db.Model):
        __tablename__ = "my_model"
        # Define columns, etc.

    return MyModel
```

To define multiple classes, define them inside the `create` function and return them as a tuple. That is, return them
in list separated by columns:

`return MyModelOne, MyModelTwo`

These classes can be accessed from your Python code using, for example, `db.MyModel`.

### Further Reading ###
The SQLAlchemy documentation regarding its
[ORM system](https://docs.sqlalchemy.org/en/13/orm/extensions/declarative/basic_use.html) contains further information
on how to define different columns (also called "attributes") as well as relationships between tables. There are just
two slight changes to the Python syntax when working with BOFS:

* Instead of importing the specific SQLAlchemy models, just prefix what you want with `db`.
* Instead of inheriting from `Base`, where `Base = declarative_base()`, just use `db.Model`.

Custom Export Columns
---------------------
By default, you can view and export data collected in your database tables on the Administration section of BOF, by viewing a table and clicking "Export as CSV". However, this approach requires additional data processing for all but the simplest use cases, and relevant information is often missing from this table (e.g., assigned condition) and must be added in after the export. A more automated approach that allows you to include all relevant information and transform your data in different ways involves defining rules for exporting data. Once defined, your desired data will be exported alongside all of the questionnaire data on the "Export" page in a "wide" format. 

These exports use the terminology and features of SQL, so if further clarification is needed, you can refer to a SQL tutorial (e.g., https://www.sqlitetutorial.net/).

The exports are defined by declaring a variable named `EXPORT` in either your blueprint's `views.py` file or your `.cfg` file. This variable is a list of dictionaries, where each dictionary defines the columns you want to export. The dictionary can contains the following keys: 
 * **table (required):** the class name of the table you are exporting from, as a string.
 * **fields (required):** A dictionary of fields to export. This dictionary's keys are the names you want for your column, and the values are the data you want to export. This data can be the database table's column names (e.g., `my_column`) or column expressions (e.g., `sum(my_column)`). _Note:_ you will want to include an aggregate function in your field's definition (MIN, MAX, SUM, COUNT, or AVG) unless there is only one row in your table per each participant.
 * **filter (optional):** This is a SQL [WHERE](https://www.sqlitetutorial.net/sqlite-where/) expression. This can be used to omit rows from the table that are not of interest (e.g., `my_column > 1` or `my_column != 'text'`).
 * **group_by (optional):** This a SQL [GROUP BY](https://www.sqlitetutorial.net/sqlite-group-by/) expression. If the table you are exporting from has groups of repeated measures that you want to analyze separately then you will need to make use of this. Each unique entry in the grouped column will have a corresponding column in the export. For example, if you had participants complete a task over multiple days, you could group by `day` and you will end up with a column for each day (e.g., `monday_my_column`, `tuesday_my_column`, etc.). It is also possible to group by multiple columns by specifying a list of column names (each a string).
 * **order_by:** This is a SQL [ORDER BY](https://www.sqlitetutorial.net/sqlite-order-by/) expression. It determines the order of the columns in the export. 
* **having:** This a SQL [HAVING](https://www.sqlitetutorial.net/sqlite-having/) expression. It can only be used if `group_by` is used.

A dictionary can be defined in several different places to define how you want to export your data. 
* It can be defined in your `views.py` file in a variable called `EXPORT`. This variable should be a list of dictionaries.
* It can be defined in a `.json` file that defines the associated table (located in the `/tables` directory) in a list labelled `exports`:
``` json
{
  "columns": {...},
  "exports": [
    ...
  ]
}
``` 
* It can be defined inside of your project's configuration file, just add them to a list inside of a variable named `EXPORT`.

### Examples ###

Consider the following `models.py`:

```python
def create(db):
    class Trial(db.Model):
        __tablename__ = "trial"
        trialID = db.Column(db.Integer, primary_key=True, autoincrement=True)
        participantID = db.Column(db.Integer, db.ForeignKey('participant.participantID'))
        duration = db.Column(db.Float, nullable=False, default=0.0)
        avgFps = db.Column(db.Float, nullable=False, default=0.0)
        trialNumber = db.Column(db.Integer, nullable=False, default=0)
        sessionNumber = db.Column(db.Integer, nullable=False, default=0)

    return Trial
```

**Example 1:** `avgFps` logs the framerate the participant experienced for each trial. If we want to know the participants average FPS throughout all of their trials, we can use the following export:

```python
{
  'table': 'trial',
  'filter': '',
  'fields': {'average_fps': 'avg(avgFps)'}
}
```
This will add a new column to the export, `avg(avgFps)` which contains the average of all of the average framerates.

**Example 2:** If we wanted to calculate the total duration of all trials after the first 10 trials, grouped by session (i.e., one column per session), we can use the following export:

```python
{
  'table': 'trial',
  'group_by': 'sessionNumber',
  'order_by': 'sessionNumber',
  'filter': 'trialNumber > 10',
  'fields': {'total_play_time': 'sum(duration)'}]
}
```

This will add one column for each unique sessionNumber, in the form of `sessionNumber_sum(duration)`.

Accessing Tables from Python
----------------------------
From your python code, import `db` from `BOFS.globals`.

```python
from BOFS.globals import db
```

The `db` object provides access to all database-related functionality.

### Reading Data ###
* Queries can be completed by using `db.session`. Refer to the SQLAlchemy documentation on
[using the session](http://docs.sqlalchemy.org/en/rel_0_9/orm/session.html).
* Running raw queries can be done with: `result = db.engine.execute("sql here")`

The recommended method is using `db.session`.

**Example:** Getting a list of all participants who have finished the experiment.

```python
finished_participants = db.session.query(db.Participant).filter(db.Participant.finished == True).all()
```

See the SQLAlchemy documentation on [querying with the ORM](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#querying)
for more details.

### Inserting Data ###
Using SQLAlchemy you create new database rows by creating new instances of your model classes. You then set your
attributes, indicate to the session that you want to add a new row, and commit your changes.

For example:
```python
newRow = db.MyModel()
newRow.column1 = "test"

db.session.add(newRow)
db.session.commit()
```

See the SQLAlchemy documentation on [adding and updating objects](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#querying)
for more details.

Loading Blueprints
==================
Blueprints will load automatically if they are placed in the correct directory.