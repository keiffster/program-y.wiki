# Configuration File

Configuration is passed as parameter to the Python script using the --config option

    python3 ../../src/programy/clients/console.py --config ./config.yaml --cformat yaml --logging ./logging.yaml 

You can either specify the format with --cformat option, or the system will try and determine the format from the file extension of the config file you pass in the --config option

Configuration file can be either
* yaml
* json
* xml

For this tutorial, we will focus on the Yaml version, but the names of values are the same. An example of a basic configuration file using Yaml file format is below

## Bot Root
In many of the paths defined in the configuration file, you will see a reference to a variable $BOT_ROOT. This allows the configuration file to be separate from many of the data files, or allows you to use partial paths when defining your config options.

Bot Root is set in one of 2 ways, either

* --bot_root. By passing this as a parameter to the client app, the full path given as the value is used in place of $BOT_ROOT
* default. If no parameter is passed to the client, then the current directory is used, and $BOT_ROOT is set to '.' 

When the configuration file is loaded for the first time, the $BOT_ROOT is replaced with the value from one of the 2 options above.


# Logging Configuration

Program-Y using Python logging for all logging output. For a full description of how to specify logging configuration options see the [Python Logging Documentation](https://docs.python.org/3/library/logging.config.html#user-defined-objects)

The current logging file is as follows and is a good start which logs all output to /tmp/y-bot.log

    version: 1
    disable_existing_loggers: False

    formatters:
      simple:
        format: '%(asctime)s  %(name)-10s %(levelname)-7s %(message)s'

    handlers:
      file:
        class: logging.handlers.RotatingFileHandler
        formatter: simple
        filename: /tmp/y-bot.log

    root:
      level: DEBUG
      handlers:
          - file

# Example Configuration File

    brain:
        supress_warnings: true
        allow_system_aiml: true
        allow_learn_aiml: true
        allow_learnf_aiml: true

        files:
            aiml:
                files: $BOT_ROOT/aiml
                extension: .aiml
                directories: true
            sets:
                files: $BOT_ROOT/sets
                extension: .txt
                directories: false
            maps:
                files: $BOT_ROOT/maps
                extension: .txt
                directories: false
            denormal: $BOT_ROOT/config/denormal.txt
            normal: $BOT_ROOT/config/normal.txt
            gender: $BOT_ROOT/config/gender.txt
            person: $BOT_ROOT/config/person.txt
            person2: $BOT_ROOT/config/person2.txt
            predicates: $BOT_ROOT/config/predicates.txt
            pronouns: $BOT_ROOT/config/pronouns.txt
            properties: $BOT_ROOT/config/properties.txt
            triples: $BOT_ROOT/config/triples.txt
            preprocessors: $BOT_ROOT/config/preprocessors.conf
            postprocessors: $BOT_ROOT/config/postprocessors.conf

        services:
            REST:
                path: programy.utils.services.rest.GenericRESTService
            Pannous:
                path: programy.utils.services.pannous.PannousService
            Pandora:
                path: programy.utils.services.pandora.PandoraService
            Wikipedia:
                path: programy.utils.services.wikipediaservice.WikipediaService

    bot:
        license_keys: $BOT_ROOT/config/license.keys
        prompt: ">>>"
        initial_question: Hi, how can I help you today?
        default_response: Sorry, I don't have an answer for that!
        exit_response: So long, and thanks for the fish!
        override_predicates: true
