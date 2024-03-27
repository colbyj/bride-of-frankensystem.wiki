Please visit [https://bride-of-frankensystem.readthedocs.io/en/latest/](https://bride-of-frankensystem.readthedocs.io/en/latest/) for the most up to date documentation.

Project Structure
=================
BOFS is intended to be installed as a Python library and then used for one or more projects. These projects will contain
the following files and directories:

* `/project.toml` (A file that defines project-related settings.)
* `/questionnaires` (The directory in which you will place all json-defined questionnaires.)
* `/templates` (A directory that you can use to add your own or override the default Flask/Jinja2 templates.)
* `/templates/instructions` (Adding an HTML file to this directory makes it accessible at the `/instructions/<file_name>` URL. This is intended as a convenient way of showing text instruction pages.)
* `/tables` (A directory that you can use to define custom database tables that you can use for logging. Database table definitions are in the `.json` format and two examples are provided in the [advanced example](https://github.com/colbyj/bride-of-frankensystem-examples/tree/master/advanced_example).)

You can also create custom _blueprints_, with each blueprint receiving its own folder. This is how you add custom pages to your BOFS project.

The run.py File
---------------
**WARNING! This approach is deprecated in BOFS 2.0. Projects should now be started by the `BOFS` system command.**

This file typically performs the following:

1. Adds the `app` directory to the current working path.
2. Creates the `app` variable, which is an instance of the `Flask` class
   ([see the Flask API for details](https://flask.palletsprojects.com/en/1.1.x/api/#flask.Flask))
3. If this file is being executed as the application entry point, then `app.run()` is used to start the HTTP server.
   The `run()` method accepts the following arguments:
   * `host` - a string that is an ip address or valid host name that the server will listen on.
     The default is `'127.0.0.1'` (the loopback address). Using `'0.0.0.0'` will result in the server listening on all
     valid hosts.
   * `port` - an integer that is the TCP port that the web server will use. The default is `5000`. This can be whatever
     you want, provided it is not already in use. The default port for HTTP is `80`.

Upon running this script your BOF project will be visible at the specified host and port. By default this will be
<http://127.0.0.1:5000>.

This is also the file where you will specify whether to enable debug mode. If you specify `app.debug = True` in the
file before `app.run()`, then BOF's debug mode will be enabled. This makes use of Flask's built-in web server and
debugging tools, and additionally provides a toolbar at the bottom of most of your project's pages that allows you to
skip pages in the experiment or restart, among other actions.

### Deploying Your Project

BOF is set up to run your project using [Eventlet](https://eventlet.net/) when you specify `app.debug = False`. This 
starts BOF using the relatively high-performance web server provided by Eventlet, which is capable of handling many
concurrent connections and is suitable for BOF's use cases.


The Configuration File
----------------------
Your project's configuration file (the `.toml` in your project root) file defines a number of important settings within BOF and Flask (as noted
[here](https://flask.palletsprojects.com/en/1.1.x/api/?highlight=config#flask.Config)). You will want to change the
following settings:

* `SQLALCHEMY_DATABASE_URI` - This is the SQLAlchmy URI for your database
  (<https://docs.sqlalchemy.org/en/13/core/engines.html>). If using SQLite, then you will likely want to change the
  database filename to match your project's name.
* `SECRET_KEY` - This is used internally by Flask to secure your cookies. If this isn't unique, your session may behave
  strangely. You can follow the suggestion in the Flask documentation for generating a unique key
  ([here](https://flask.palletsprojects.com/en/1.1.x/config/#SECRET_KEY)), or you could mash buttons on your keyboard.
* `TITLE` - By default this is used for the HTML page title and shows at the top of the template.
* `ADMIN_PASSWORD` - This will be used to access the admin pages and should be something that isn't easy to guess.
  However, it is stored in plain text, so you should avoid using your primary password (for example).
* `PAGE_LIST` - This defines the order of pages in the experiment and is described in more detail later.
* `CONSENT_TEXT` - A consent form is normally part of an experiment, and so you will want to set this to your consent
  text, formatted in HTML. If you use triple quotes, you can specify text over multiple lines and include quotation
  marks directly without escaping.

Some additional settings include:
* `CONDITIONS_NUM` - If this is set >1, participants will be assigned a condition after completing the consent form.
  - Participants will be evenly distributed among the conditions.
  - Participants that abandon the task will have their condition reset.
  - If the `start_mturk` page is used, then participants that enter the same MTurkID as a previous participant
    will get assigned the same condition (to prevent participants from gaming the system to get assigned their preferred
    condition).
  - If this is `1` or `0`, then participants will not be assigned a condition.
  - Assigned conditions can be accessed within templates or in `views.py` files via `session['condition']`.
* `USE_BREADCRUMBS` - (`True` or `False`) Show or hide the simple progress list on the top of the page.
  This is `True` by default.
* `USE_LOGO` - (`True` or `False`) Show or hide the top logo. This is `True` by default (although there is no logo file by default, so no logo will show).
* `ALLOW_RETAKES` - (`True` or `False`) If the `start_mturk` route is used, and the specified Worker ID was used previously, the session data will be loaded in. However, if the past attempt was completed and `ALLOW_RETAKES` is `True`, then that finished attempt will not be loaded in, and the participant can complete the task again.

Advanced users may be interested to know that they can define their own settings here. Settings can be accessed from
Python code using `current_app.config["MY_SETTING"]`. Flask's config is just a Python dictionary.

Note that despite the `.cfg` extension, this file actually uses Python syntax.


Questionnaires
==============
Experiments often include a survey component, and so BOF provides a system in which you can define and display custom
questionnaires. This system makes use of `.json` files, which make use of a notation that is relatively easy for
humans to read and understand. Questionnaires should be placed inside of the `/app/questionnaires` directory.

Further reading: [Creating custom questionnaires](questionnaires)


Page Sequence
=============
As mentioned, the `.cfg` file includes the `PAGE_LIST` variable that is used to define the sequence of pages in your
experiment. There is no limit on the number of pages you can use in your experiment, but there are two pages you need
to include in your project at a minimum.

* One of the following:
  - `create_participant` - This is the starting point of the experiment. It adds the participant to the database,
    assigns the participant a condition (depending on `NUM_CONDITIONS`), marks the user's start time, and sets up the
    user's local session.
  - `consent` - This first shows the user a consent form that they must agree to and then does everything that
    `create_participant` does once consent is given.
* The `end` page. This marks the participant as having completed the experiment, records their completion time, and
  thanks them for their participation. If the `start_mturk` page was used, or the participant was assigned a completion
  code through some other means, then this page also displays that code.

Note that if you want to add custom logic for assigning users to conditions, there are variants of the two start options
that omit this step: `create_participant_nc` and `consent_nc`. This is intended for advanced users only.

`PAGE_LIST` is a comma separated list of pages that are defined with the format:
`{'name': 'Consent', 'path': 'consent'}`. The 'name' is what the end user will see in the HTML title and in the
breadcrumb listing (if enabled). The 'path' is the url path (without the `http://host:port/` portion) of the page you
would like to display.

**Notes**
* Each path specified in the page list must be unique.
* Custom paths are defined in Blueprints. See the [Custom Pages](custom-pages) section of the wiki.
* If you have multiple pages with the same name (such as "Questionnaire"), they will be grouped together in the
  "breadcrumb"-style progress status. For example "Questionnaire (5)" if there are 5 in the group or "Questionnaire
  (2 of 5)" if the participant is viewing the 2nd questionnaire in the group.



Routing by Condition
--------------------
One simple way of making use of assigned conditions is to define specific page sequences for users based on their
assigned condition number. These are added in place of a single page. For example (in `toml` format):

```toml
    PAGE_LIST = [
        {name='Consent', path='consent'},
        {name='Questionnaire', path=questionnaire/example'},
        {conditional_routing=[
            {condition=1, page_list=[
                {name='Task Instructions', path='instructions/1'}
            ]},
            {condition=2, page_list=[
                {name='Task Instructions', path='instructions/2'}
            ]}
        ]},
        {name='End', path='end'}
    ]
```

Special URLs
------------
Bride of Frankensystem includes a number of pages by default that can be used within your page list.

* URLs relating to setting up the participant in the database:
  - `consent`, `consent_nc` - As mentioned earlier, both of these show the consent form. The `_nc` version does so
    without also assigning the user to a condition.
  - `create_participant`, `create_participant_nc` - Also mentioned earlier, these two URLs set up the user in the
    database and redirects the user to the next page.
  - `assign_condition` - If for some reason you wanted to hold off assigning a participant to a condition, you can use
    this URL to assign that condition later, using the default behavior for doing so.
  - `start_mturk` - If this experiment is being deployed on Mechanical Turk, you can use this URL to ask the user to
    provide their unique Worker ID. This will fetch the condition if they are attempting this task for the session time
    as well as assign them a unique completion code that will be displayed at `end`.
* URLs relating to navigating the experiment:
  - `redirect_next_page`, `redirect_previous_page` - These two URLs make use of `session['currentUrl']` to redirect
    the user to either the next or previous page.
  - `redirect_from_page/<page>`, `redirect_to_page/<page>` - These two URLs take in a page's URL as a parameter and
    either redirect from that page to the next page in the list, or redirects the user directly to the specified page.
  - `current_url` - This URL simply displays what URL the user is supposed to currently be viewing.
  - `restart` - This URL can be used to reset the current user's session and redirect them to the start of the
    experiment so that they can attempt it again.
* Instructions
  - `instructions/<name>` - The need to display a static page with instructions is common, so a convenient method of
    doing this is provided. Instruction pages can be placed inside the `/app/templates/instructions` directory as `.html`
    files that contain just the HTML needed for the instructions. Templates are applied to theme the page appropriately
    and provide a button to continue on with the experiment. `<name>` should be the filename without the `.html`
    extension.
* Questionnaires
  - `questionnaire/<name>` - Display the questionnaire with a given name. The name should match the name in the
    `/app/questionnaires` directory (without the `.json` extension).
  - `questionnaire/<name>/<tag>` - Like above, but with a 'tag'. This is to be used if you want to display the same
    questionnaire multiple times (e.g., 'before' and 'after').
* `end` - As mentioned earlier, all experiments should finish with this. Any URLs specified in the page list after this
  URL will be inaccessible.


Custom Pages
============
If you want to display your own custom pages, you will need to extend your project with a [blueprint](https://flask.palletsprojects.com/en/1.1.x/tutorial/views/). You should familiarizing yourself with Flask's [Quickstart](https://flask.palletsprojects.com/en/1.1.x/quickstart/) guide. In particular, you should review the sections on [routing](https://flask.palletsprojects.com/en/1.1.x/quickstart/#routing), [variable routing](https://flask.palletsprojects.com/en/1.1.x/quickstart/#variable-rules), [URL building](https://flask.palletsprojects.com/en/1.1.x/quickstart/#url-building), [HTTP methods (GET and POST)](https://flask.palletsprojects.com/en/1.1.x/quickstart/#http-methods), [static files](https://flask.palletsprojects.com/en/1.1.x/quickstart/#static-files) and [rendering templates](https://flask.palletsprojects.com/en/1.1.x/quickstart/#rendering-templates). 

You can refer to the [advanced example](https://github.com/colbyj/bride-of-frankensystem-examples/tree/master/advanced_example) to see how these aspects of Flask are utilized in BOFS.

See [Custom Pages](custom-pages) for more details.

Starting a New Project
======================
It is recommended that you use one of the examples as a starting point for your own project.

1. Install BOFS and its prerequisites (see the [Installation Instructions](https://github.com/colbyj/bride-of-frankensystem#installation))
2. Copy the [minimal example](https://github.com/colbyj/bride-of-frankensystem-examples/tree/master/minimal_example) to a new directory.
3. Open up your terminal, navigate to the directory, and run `BOFS minimal.toml -d`.
4. Go to http://localhost:5000/ to test it.
