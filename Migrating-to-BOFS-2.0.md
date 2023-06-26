For the most part, BOFS 2.0 is backwards compatible with older versions of BOFS. Your old questionnaires and blueprints will work, however, the configuration file and the method used for starting BOFS has changed and your project will likely not run if you try to run it as you were before. 

# Breaking changes --- You _must_ consider these to get your project working
* BOFS no longer supports 2.7x -- you must use Python 3.7.x or newer.
* run.py files are no longer used. You must specify your port in your configuration file and start your project via the `BOFS` command (that command is installed when you install BOFS via `pip`).
* Consent HTML code should no longer be included in your configuration file. It should be in a `consent.html` file in the same directory as your configuration file. 

# Strongly recommend changes --- It is highly recommended that you adjust these parts of your project
* The recommended format for the config file is now `.toml` instead of `.cfg`. The `.cfg` file was really a Python file in disguise. All examples and documentation moving forward will be in this format.

