Configuration File Writer is a simple tool that can create a default config.yaml file with a complete set of default values

```bash
python3 -m programy.config.writer --file <name of file> -clients <list of clients to create or all>
```

This will write a config.yaml file to the file name in the -f option and create config for one of more clients listed in the -clients list. This list can be

* console
* socket
* slack
* telegram
* twitter
* xmpp
* rest
* facebook
* kik
* line
* twilio
* viber
* sanic
* all - Creates client configurations for all the clients above

## Examples
```bash
python3 -m programy.config.writer --file /tmp/config.yaml --clients all --defaults
python3 -m programy.config.writer --file /tmp/config.yaml --clients all
python3 -m programy.config.writer --file /tmp/config.yaml --clients console, twitter --defaults
```