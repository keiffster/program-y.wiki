# Client Configuration

All the clients have the same set of command line options which ar used to control initial startup

* --bot_root. Root folder for all bot configuration data
* --config [path to configuration file]. Specifies the configuration file to use to run the client. See [Configuration](./Configuration) for more details of configuration settings
* --cformat [yaml|json|xml]. Optionally specifies the format of the config file. If not specified programy will use file extension to work out the format
* --logging [path to logging configuration file]. Path to logging configuration file
* --noloop. Do not enter conversation loop. Only useful when debugging program start up. Program will run through startup, load configuration, and all grammars and then exit.
* --context. Provides an additional layer of debug information when using the console client. See [Debugging Your AIML](./Debugging-Your-AIML) for more on this option and other debugging settings

## Available Clients
There are several other clients you can use to run Program-Y once you are comfortable in getting started with the Console client. For a full list see [Clients](./Clients)

  * [Alexa](./Client-Alexa)
    * Also available via [Google DialogFlow](./Client-Google)
  * [Cisco Spark (via Google)](./Client-Google)
  * [Console](./Client-Console)
  * [Dialogflow Phone Gateway](./Client-Google)
  * [Embeddable](./Client-Embeddable)
  * [Facebook](./Client-Facebook)
    * Also available via [Google DialogFlow](./Client-Google)
  * [Google DialogFlow](./Client-Google)
  * [Kik](./Client-Kik)
    * Also available via [Google DialogFlow](./Client-Google)
  * [LINE](./Client-LINE)
    * Also available via [Google DialogFlow](./Client-Google)
  * [Microsoft Cortana (via Google)](./Client-Google)
  * [Multi Client Bot](./Client-Multi)
  * [REST](./Client-REST)
  * [Slack](./Client-Slack)
    * Also available via [Google DialogFlow](./Client-Google)
  * [Socket](./Client-Socket)
  * [Skype (via Google)](./Client-Google)
  * [Test Runner](./Client-TestRunner)
  * [Telegram](./Client-Telegram) 
    * Also available via [Google DialogFlow](./Client-Google)
  * [Twilio IP (via Google)](./Client-Google)
  * [Twilio SMS](./Client-Twilio)
    * Also available via [Google DialogFlow](./Client-Google)
  * [Twitter](./Client-Twitter)
    * Also available via [Google DialogFlow](./Client-Google)
  * [Viber](./Client-Viber)
    * Also available via [Google DialogFlow](./Client-Google)
  * [Web Client](./Client-WebChat)
    * Also available via [Google DialogFlow](./Client-Google)
  * [XMPP](./Client-XMPP)


