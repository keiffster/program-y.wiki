# Running the Client

To run the client, use a derivative of the following script

    #! /bin/sh
    clear
    export PYTHONPATH=../../src:../../libs/MetOffer-1.3.2:.
    python3 ../../src/programy/clients/rest.py --config ./config.yaml --cformat yaml --logging ./logging.yaml --debug

# Configuration Settings

    rest:
      host: 127.0.0.1
      port: 5000
      debug: false

    * [REST](./Config_Clients_Rest)
