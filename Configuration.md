Configuration is passed as parameter to the Python script using the --config option

    python3 ../../src/programy/clients/console.py --config ./config.yaml --cformat yaml --logging ./logging.yaml --debug

You can either specify the format with --cformat option, or the system will try and determine the format from the file extension of the config file you pass in the --config option

Configuration file can be either
* yaml
* json
* xml

For this tutorial, we will focus on the Yaml version, but the names of values are the same. An example of a basic configuration file using Yaml file format is below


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

## Bot Configuration

    license_keys: $BOT_ROOT/config/license.keys
  

    prompt: ">>>"

      
    initial_question: Hi, how can I help you today?

  
    default_response: Sorry, I don't have an answer for that!

    
    exit_response: So long, and thanks for the fish!

    
    override_predicates: true


## Brain Configuration

## Logging Configuration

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

