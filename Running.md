# Before Running

Make sure you have all of the required Python dependencies installed. This is done using python3-pip and the requirements.txt file

```bash
python3-pip -r requirements.txt
```

# Running the Console Client
The Console client is found in the Python module programy.clients.console. This takes a number of command line options. 

The client needs a numbmer of command line options to provide paths to configuration files. These are:-

* --bot_root. Root folder for all bot configuration data
* --config [path to configuration file]. Specifies the configuration file to use to run the client. See [Configuration](./Configuration) for more details of configuration settings
* --cformat [yaml|json|xml]. Optionally specifies the format of the config file. If not specified programy will use file extension to work out the format
* --logging [path to logging configuration file]. Path to logging configuration file
* --noloop. Do not enter conversation loop. Only useful when debugging program start up. Program will run through startup, load configuration, and all grammars and then exit.
* --context. Provides an additional layer of debug information when using the console client. See [Debugging Your AIML](./Debugging-Your-AIML) for more on this option and other debugging settings

A typical startup script or command line executed from the root of one of the current bot folders, therefore looks something like

```bash
python3 ../../src/programy/clients/console.py --config ./config.yaml --cformat yaml --logging ./logging.yaml
```

You will also need to ensure that you have set the PYTHONPATH correctly. The following example is for running a console app from the root of one of the bot folders.

```bash
export PYTHONPATH=../../src:../../libs/MetOffer-1.3.2:. 
```

Therefore the easiest way is to use one of the .sh scripts found in the bot folders such as

```bash
/bots/y-bot/y-bot.sh
/bots/alice2/alice2.sh
/bots/rosie/rosie.sh
```

## Other Clients
There are several other clients you can use to run Program-Y once you are comfortable in getting started with the Console client. For a full list see [Clients](./Clients)

