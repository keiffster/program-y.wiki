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

## Configuration Sections

The configuration file is made upon a number of distinct sections. These sections creation a hierarchy of configuration which reflects how the client, bot and brain elements work together.

At the core is a Client. There are a range of clients which offer different interfaces such as simple Console REPL interface to more complex social media platforms such as Facebook, Slack, Twitter etc.

* [Clients](./Config_Clients)
  * [Console](./Config_Clients_Console)
  * TCP Socket
  * Web Socket
  * [REST](./Config_Clients_Rest)
  * [Web Chat](./Config_Clients_WebChat)
  * [Twitter](./Config_Clients_Twitter)
  * [XMPP](./Config_Clients_XMPP)
  * Slack
  * Telegram
  * Alexa
  * Facebook
  * Kik
  * Line
  * Twilio
  * Viber

A client configuration section is made up of the following elements

  * [Bot](./Config_Client)
    * [Scheduler](./Config_Scheduler)
    * [Storage](./Config_Storage)
    * [Renderer](./Config_Renderer)

Each Client contains the reference to one or more bots. A bot is the foundation of out chatbot and manages basic sentence spelling, splitting and joining and then asking the appropriate brain to answer the question(s) it has identified.

  * [Bot](./Config_Bot)
    * [Spelling](./Config_Bot_Spelling)
    * [Sentence Joiner](./Config_Bot_Joiner)
    * [Sentence Splitter](./Config_Bot_Splitter)

A brain is made up of AIML Categories and associated data files along with other configuration elements to control the input and output of the conversation

  * [Brain](./Config_Brain)
    * [Overrides](./Config_Brain_Overrides)
    * [Defaults](./Config_Brain_Defaults)
    * [Binaries](./Config_Brain_Binaries)
    * [BrainTree](./Config_Brain_Braintree)
    * [Services](./Config_Brain_Services)
    * [Security](./Config_Brain_Security)
    * [OOB](./Config_Brain_OOB)
    * [Dynamic Sets, Map & Vars](./Config_Dynamics)
    * [Tokenizer](./Config_Brain_Tokenizer)
    * [Debug Files](./Config_Brain_Debug_Files)
 


