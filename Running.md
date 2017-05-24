# Running the Console Client
The Console client is found in the Python module programy.clients.console. This takes a number of command line options. The most basic way to run the client is therefore use the following  command from within /src folder:-

    python3 ./programy/clients/console.py

The client however needs a numbmer of command line options to provide paths to configuration files. These are:-

* --bot_root. Root folder for all bot configuration data
* --config [path to configuration file]. Specifies the configuration file to use to run the client. See [Configuration](./Configuration) for more details of configuration settings
* --cformat [yaml|json|xml]. Optional specifies the format of the config file. If not specified programy will use file extension to work out the format
* --logging [path to logging configuration file]. Path to logging configuration file
* --noloop. Do not enter conversation loop. Only useful when debugging program start up. Program will run through startup, load configuration and all grammars and then exit.

        self.parser.add_argument('--bot_root', dest='bot_root', help='root folder for all bot configuration data')
        self.parser.add_argument('--config', dest='config', help='configuration file location')
        self.parser.add_argument('--cformat', dest='cformat', help='configuration file format (yaml|json|ini)')
        self.parser.add_argument('--logging', dest='logging', help='logging configuration file')
        self.parser.add_argument('--noloop', dest='noloop', action='store_true', help='do not enter conversation loop')


A typical startup script or command line therefore looks something like

    python3 ../../src/programy/clients/console.py --config ./config.yaml --cformat yaml --logging ./logging.yaml


## Other Clients
There are several other clients you can use to run Program-Y once you are comfortable in getting started with the Console client, this include 

  * [Console](./Console-Client)
  * [Twitter](./Twitter-Client)
  * [XMPP](./XMPP-Client)
  * [REST](./REST-Client)
  * [Web Chat](./WebChat-Client)
  * Slack - TBD
  * Facebook - TBD
  * Skype - TBD
  * [Test Runner](./TestRunner-Client)
