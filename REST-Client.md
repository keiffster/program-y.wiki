# Overview

## Running the Client

To run the client, use a derivative of the following script

```bash
    #! /bin/sh
    clear
    export PYTHONPATH=../../src:../../libs/MetOffer-1.3.2:.
    python3 ../../src/programy/clients/rest.py --config ./config.yaml --cformat yaml --logging ./logging.yaml --debug
```

### Using Curl
```bash
curl 'http://localhost:5000/api/v1.0/ask?question=hello+world&sessionid=1234567890'
```



## Configuration Settings

Configuration settings are described in the Wiki page [REST Configuration](./Config_Clients_Rest)
