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

# Bot Configuration

    license_keys: $BOT_ROOT/config/license.keys
  
Specifies where the license keys are located. For more information on the format and content of this file see [License Keys](./License_Keys)


    prompt: ">>>"

Which string to display as the question input
      
    initial_question: Hi, how can I help you today?

When Program-Y starts, it needs a question to start the conversation.
  
    default_response: Sorry, I don't have an answer for that!

If Program-Y cannot find a valid response then it displays this string. Alternatively you can build a grammar <pattern>*</pattern> and provide a more random/structure response. Rosie does this in the udc_aiml file
    
    exit_response: So long, and thanks for the fish!

Displayed when you exit Program-Y, typically when you type Ctrl-C
    
    override_predicates: true

If set to true, then if a conversation attempts to set a global predicate then the value is changed and becomes known throughout the bot. If false then you cannot change the value of global predicates

# Brain Configuration

The first part of the brain configuration specifies some system settings that affect how the program operates

    brain:
        supress_warnings: true
        allow_system_aiml: true
        allow_learn_aiml: true
        allow_learnf_aiml: true

The following describes each setting

    supress_warnings: true
  
If specified as true displays AIML parse errors in the log file as the files are loaded. If false nothing is displayed

    allow_system_aiml: true
  
Set to true if you want to allow the use of the system grammar tag. Warning, this can provide access to the underlying operating system.

    allow_learn_aiml: true
  
If true the learn tags are evaluated and for the period of a users conversation new knowledge can be acquired

    allow_learnf_aiml: true

If true the learnf tags are evaluated and new knowledge is written to aiml files. These files will then be loaded during the next execution those making the new knowedge permanent.

## Brain Files

The files section of the brain cofiguration specifies the location of all the various aiml and config files used by the brain. The configuration is either the specification of a directory, file extension to load andwhether to search sub directions, or the specification of a single file.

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

The following describes each setting

           aiml:
                files: $BOT_ROOT/aiml
                extension: .aiml
                directories: true

Specifies the location of AIML files to load into the brain

            sets:
                files: $BOT_ROOT/sets
                extension: .txt
                directories: false

Specifies the location of sets to load into the brain

            maps:
                files: $BOT_ROOT/maps
                extension: .txt
                directories: false

Specifies the location of maps to load into the brain

            denormal: $BOT_ROOT/config/denormal.txt

Specifies the location of file which contains all denormalisation substitutions that can be applied via the <denormalize> tag

            normal: $BOT_ROOT/config/normal.txt

Specifies the location of file which contains all normalisation substitutions that can be applied via the <normalize> tag

            gender: $BOT_ROOT/config/gender.txt

Specifies the location of file which contains all gender substitutions that can be applied via the <gender> tag

            person: $BOT_ROOT/config/person.txt

Specifies the location of file which contains all person substitutions that can be applied via the <person> tag

            person2: $BOT_ROOT/config/person2.txt

Specifies the location of file which contains all person2 substitutions that can be applied via the <person2> tag

            predicates: $BOT_ROOT/config/predicates.txt

Specifies the location of file which contains all predicates substitutions that can be applied via the <predicaye> tag

            pronouns: $BOT_ROOT/config/pronouns.txt

Specifies the location of file which contains all pronouns substitutions that cna can applied via the <pronoun> tag

            properties: $BOT_ROOT/config/properties.txt

Specifies the location of file which contains all properties substitutions that can be applied via the <properties> tag

            triples: $BOT_ROOT/config/triples.txt

Specifies the location of file which contains all triples settings that cna be applied via the <triples> tag. Note this is pandora/Alice specific and at this time, I literally have no idea how it works !

            preprocessors: $BOT_ROOT/config/preprocessors.conf

Specifies the location of the file that contains all the preprocessors that are applied to the submitted question. These typically remove punctuation, normalise grammar and sort out any formatting. For more information of available preprocessors and what each of them do see [PreProcessors](./Preprocessors)

            postprocessors: $BOT_ROOT/config/postprocessors.conf

Specifies the location of the file that contains all the postprocessors that are applied to the generated response. These typically denormalise grammar and sort out any formatting. For more information of available preprocessors and what each of them do see [PostProcessors](./Postprocessors)


## Brain Services

The services section of the brain configuration is used to specify configuration information for services which are called from the <sraix> tag

            REST:
                path: programy.utils.services.rest.GenericRESTService
            Pannous:
                path: programy.utils.services.pannous.PannousService
            Pandora:
                path: programy.utils.services.pandora.PandoraService
            Wikipedia:
                path: programy.utils.services.wikipediaservice.WikipediaService

The following describes each setting

    REST:
        path: programy.utils.services.rest.GenericRESTService

Specifies the path to the python module which contains the generic REST service

    Pannous:
        path: programy.utils.services.pannous.PannousService

Specifies the path to the python module which contains the service to access Pannous chatbot API

    Pandora:
        path: programy.utils.services.pandora.PandoraService

Specifies the path to the python module which contains the service to access Pandora chatbot API

    Wikipedia:
        path: programy.utils.services.wikipediaservice.WikipediaService

Specifies the path to the python module which contains the service to access Wikipedia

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
