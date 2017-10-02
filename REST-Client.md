Please note there are 2 rest clients, one which uses Flask and one use the async library Sanic. Only the Flask version currently works on all platforms. Sanic struggles to install on Windows, so until further notice only use Sanic on Linux of Max

# Overview
The REST client exposes the bot through a REST compliant API, with a GET endpoint `/api/v1.0/ask`. This endpoint takes 2 parameters
* question - which is a urlencoded question to ask. 
* sessionid - A unique identifier for the client

The client returns a response as a JSON package of the format containing a response object and the HTTP status code as follows

```json
[
  {
    "response": {
      "answer": "Greetings!", 
      "question": "hello world", 
      "sessionid": "1234567890"
    }
  }, 
  200
]
```

## Running the Client

To run the client, use a derivative of the following script

```bash
    #! /bin/sh
    clear
    export PYTHONPATH=../../src:../../libs/MetOffer-1.3.2:.
    python3 ../../src/programy/clients/rest.py --config ./config.yaml --cformat yaml --logging ./logging.yaml --debug
```

### Using Curl
You can test the client using curl using the following command
```bash
curl 'http://localhost:5000/api/v1.0/ask?question=hello+world&sessionid=1234567890'
```
This will return the following response against Y-Bot
```json
[
  {
    "response": {
      "answer": "Greetings!", 
      "question": "hello world", 
      "sessionid": "1234567890"
    }
  }, 
  200
]
```
## Configuration Settings

Configuration settings are described in the Wiki page [REST Configuration](./Config_Clients_Rest)
