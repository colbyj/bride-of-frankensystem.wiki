Bride of Frankensystem includes a simple questionnaire system for displaying static questionnaires. These questionnaires
are defined in the JSON language so that they can be easily re-used across multiple projects and shared.

*For a complete example questionnaire, or for a starting point, see `/examples/minimal/app/questionnaires/example.json`*

Adding Questionnaires to Your Experiment
========================================

Like with other pages in your experiment's page sequence, questionnaires must be added to the `PAGE_LIST` variable to be
displayed to the user. After adding the questionnaires `.json` file to `/app/questionnaires`, you then add a entry to
this list.

For example, the `my_questionnaire.json` file will have the entry:

    `{'name': 'Questionnaire', 'path': 'questionnaire/my_questionnaire'}`

Doing this signals BOFS that a database table should be created for the questionnaire. Once the experiment is run, this
table with get created.

If changes are made to the questionnaire, the table will _not_ get updated to match. This is a problem any time a
question ID changes or whenever a new question gets added. To correct this, you have a few options:

* If using SQLite, the delete your database file.
    - This means you lose all your data. This is handy when you are developing your experiment.
* `DROP` the table.
    - You lose data, but this time it's just the one table.
* Add the missing columns.
    - This can get ugly as it has the potential to leave in old columns when renaming.
    - This can be done automatically within the system when previewing questionnaires.
    - This doesn't fix issues with mismatched data types if the type was changed
* Alter the table directly.
    - This is tidiest solution if you need to modify a database with existing data. With SQLite, you would have to
      rename the table, create a new table with the correct structure and name, then copy over the data with an `INSERT
      INTO ... SELECT ...` statement. Other DBMS allow you to alter the table more directly.

If you drop the table or delete the database, you will need to restart the app in order for the table to be generated.

> **Tip:** If you're making many changes and your system is not live, you are probably better off simply using an in-memory
SQLite database by specifying the database URL as `sqlite://`. Then restarting is all that is needed after a
questionnaire is modified.
>
> **Do NOT use this when actually collecting data, as data loss is almost guaranteed.**

Previewing Questionnaires
=========================

Every questionnaire inside of the `/app/questionnaires` directory can be previewed from within BOFS via the admin panel.
This is accessed at `http://<host>:<port>/admin`, where host and port are as configured inside `run.py`.

The preview will inform you of any and all syntax errors, and offer to add columns to the database if this questionnaire
is one listed in the page sequence and it detects that there are new columns to add. For this reason, it is recommended
that you use this preview feature when developing new questionnaires.

JSON File Structure
===================
The overall structure of the json file looks like this:
```json
    {
        "title": "",
        "reference": "",
        "doi": "",
        "instructions": "",
        "code":"",
        "questions": [ ],
        "participant_calculations": {}
    }
```

* `title`:        string - Optional field used to label the questionnaire for reference only. This is never shown to participants and only shows up on the preview in the Administration section.
* `reference`:    string - Optional field to store the citation information for the questionnaire. This is never shown to participants and only shows up on the preview in the Administration section.
* `doi`:          string - Optional field to store the doi string relating to the citation. This is never shown to participants and only shows up as a link on the preview in the Administration section.
* `instructions`: string - Instructions to appear at the top of the form, before any questions are asked. Supports HTML. Optional.
* `code`:         string - For advanced users. JavaScript code to be executed at run time. Optional.
* `questions`:    list - A list of questions. Each question is defined as a dictionary of key-value pairs. Question types are shown below.
* `participant_calculations`: dictionary - A dictionary of named calculated fields. The keys are the name of the calculated field and the value is the calculation. The calculation is Python-compatible code that gets executed for the calculation. Question IDs can be used as variables, and the code is not sand-boxed in any way, so some caution is required.

Forms are stored as .json files inside the `/app/questionnaires/` directory.

> **Note:** You can safely add new fields here as desired and they will be ignored by BOFS. This can be used to add
relevant metadata for the questionnaire, including the citation, questionnaire name, or instructions to the researcher.


Input Types
===========

The following attributes are common to every type of question (except radiogrid).

* `id`:              string - Your field's unique id. **This must be completely unique within each questionnaire.**
* `questiontype`:    string - Defines the type of question/input field this is
* `instructions`:    string - Appears directly above the field to indicate what the user should enter inside the field.


Currently, the following types of input are supported:
* `radiogrid` - Display a collection of items in a grid. One row per item, with responses in a likert scale where the
                headers are shown above.
* `radiolist` - Select one option out of a list
* `checklist` - Select multiple options out of a list
* `slider` - Drag the slider to a numeric value, with optional labels on the left and right.
* `field` - Simple single-line text entry
* `num_field` - Input a single number
* `multi_field` - Multi-line text entry
* `drop_down` - Select one option from a drop-down list
* `textview` - Display plain text (HTML syntax is supported)


### radiogrid
`questiontype == 'radiogrid'`

- contains one or more horizontal rows of radio buttons.
- This input supports n-columns, and allows the researcher to provide a column header for each column.
- A selection by the user is always required

**Properties**
- `instructions`: any text that is needed directly above the radiogrid (optional, string)
- `shuffle`: should the question order be shuffled? (optional, boolean: `true` or `false`, default `false`)
- `labels`: list of strings that represent column headers (required, list of strings)
- `q_text`: list of dictionaries that describe each individual question (required)
    - `id`: unique id of the row of radio buttons (string)
    - `text`: question text (string)

**Example**
```json
    {
        "questiontype": "radiogrid",
        "instructions": "Indicate how you feel about each food item.",
        "shuffle": true,
        "labels": [
            "I hate it!",
            "",
            "Neutral",
            "",
            "I love it!"
        ],
        "q_text": [
            {
                "id": "q_1",
                "text": "Ham"
            },
            {
                "id": "q_2",
                "text": "Bacon"
            },
            {
                "id": "q_3",
                "text": "Celery"
            }
        ]
    }
```

### radiolist
`questiontype == 'radiolist'`

**Properties**
- `id`: unique id for checklist (required, string)
- `instructions`: text needed to describe what slider input represents (optional, string)
- `required`: whether or not this input is required to submit form (optional, boolean: `true` or `false`, default is `false`)
- `shuffle`: whether or not the possible response labels should be shuffled (optional, boolean: `true` or `false`, default is `false`)
- `horizontal`: should be options be listed vertically (default) or horizontally? (optional, boolean: `true` or `false`, default is `true`)
- `labels`: A list. One entry per each radio button. (required, list of strings)

**Example**
```json
    {
        "questiontype":"radiolist",
        "instructions":"Do you eat meat?",
        "id":"radiolist_1",
        "horizontal": false,
        "required": true,
        "labels":[
            "Always",
            "Sometimes",
            "Never"
        ]
    }
```

### checklist
`questiontype == 'checklist'`

**Properties**
- `id`: unique id for checklist (required, string)
- `instructions`: text needed to describe what slider input represents (optional, string)
- `shuffle`: should the order of the responses be shuffled? (optional, boolean: `true` or `false`, default is `false`)
- `horizontal`: should be options be listed vertically? (optional, boolean: `true` or `false`, default is `true`)
- `questions`: one for each checkbox. Each needs text and a unique ID. (required)

**Example**
```json
    {
        "questiontype":"checklist",
        "instructions":"choose any options...",
        "id":"checklist_1",
        "shuffle":true,
        "horizontal": false,
        "questions":[
            {
                "id":"cl_1",
                "text":"Option 1"
            },
            {
                "id":"cl_2",
                "text":"Option 2"
            },
            {
                "id":"cl_3",
                "text":"Option 3"
            }
        ]
    }
```

### slider
`questiontype == 'slider'`

**Properties**
- `id`: unique id for slider (string)
- `instructions`: text needed to describe what slider input represents (optional, string)
- `left`: text for left label (optional, string)
- `right`: text for right label (optional, string)
- `tick_count`: number of ticks represented by the slider (required, integer)
- `width`: width of drop down (optional, integer, default `400`)

**Example**
```json
    {
        "questiontype": "slider",
        "instructions": "I am a slider",
        "id": "slider_1",
        "left": "left",
        "right": "right",
        "tick_count": 5
    }
```

### field
`questiontype == 'field'`

- Standard single-line text entry field.

**Properties**
- `id`: unique id for text field (required, string)
- `instructions`: text needed to describe what field input should be (optional, string)
- `required`: whether or not this input is required to submit form (optional, boolean: `true` or `false`, default is `false`)
- `placeholder`: example text to show in field by default (optional, string)
- `width`: width of the field (optional, integer, default `400`)

**Example**
```json
    {
        "questiontype": "field",
        "instructions": "enter text",
        "placeholder": "I am a placeholder",
        "id": "input_1"
    }
```

### num_field
`questiontype == 'num_field'`

- Numeric text entry field.

**Properties**
- `id`: unique id for number field (required, string)
- `instructions`: text needed to describe what field input should be (optional, string)
- `required`: whether or not this input is required to submit form (optional, boolean: `true` or `false`, default is `false`)
- `min`: minimum range for input (optional, integer)
- `max`: maximum range for input (optional, integer)
- `width`: width of the field (optional, integer, default `400`)

**Example**
```json
    {
        "questiontype": "num_field",
        "datatype": "integer",
        "instructions": "enter a number",
        "id": "input_1"
    }
```

### multi_field
`questiontype == 'multi_field'`

- Multi-line text field.

**Properites**
- `id`: unique id for number field (required, string)
- `instructions`: text needed to describe what field input should be (optional, string)
- `required`: whether or not this input is required to submit form (optional, boolean: `true` or `false`, default is `false`)
- `placeholder`: example text to show in field by default (optional, string)
- `height`: height of multifield (optional, integer, default `80`)
- `width`: width of the field (optional, integer, default `400`)

**Example**
```json
    {
        "questiontype": "multi_field",
        "id": "big",
        "placeholder": "I am holding the place",
        "instructions": "big text field",
        "height": 100
    }
```

### drop_down
`questiontype == 'drop_down'`

**Properties**
- `id`: unique id for drop down menu (required, string)
- `instructions`: text to describe what the selection is for (optional, string)
- `required`: whether or not this input is required to submit form (optional, boolean: `true` or `false`, default is `false`)
- `items`: list of strings to describe possible selections in drop down menu (list of strings)
- `width`: width of the drop down (optional, integer, default `400`)


**Example**
```json
    {
        "questiontype": "drop_down",
        "instructions": "Which of the listed fruits is your favorite?",
        "items": [
            "apples", "oranges", "watermelon"
        ]
    }
```

### textview
`questiontype == 'textview'`

**Properties**
- `instructions`: title for block of text (optional, string)
- `text`: block of text to be displayed (optional, string)

**Example**
```json
    {
        "questiontype": "textview",
        "instructions": "Some header",
        "text": "These are some instructions which will appear wherever you place this question."
    }
```

Custom Exports
==============

If you want to perform calculations with the data captured by this questionnaire, you can do so. The calculations must be placed inside of the `participant_calculations` dictionary. The key is the variable name (that will become the column header in the export) and the value is Python code that represents the calculation. The Python code can reference any of the question `id`s within the questionnaire.

**Example**
```json
  "participant_calculations": {
    "MyVariable": "mean([id01, id02, id03, id04, id05])"
  }
```

The following functions are supported: `mean`, `variance`, `std`, and `median`.

If you have numpy installed, the functions from that package will be used. 

If you are running Python 3 without numpy, functions from the built in statistics library will be used.

If you are running Python 2.7 without numpy, custom functions will be used (see the [source code](https://github.com/colbyj/bride-of-frankensystem/blob/master/BOFS/util.py) for details).