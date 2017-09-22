# Running the Client

Use a derivative of the following script 

    #! /bin/sh
    clear
    export PYTHONPATH=../../src:../../libs/MetOffer-1.3.2:.
    python3 ../../src/programy/clients/twitter.py --config ./config.yaml --cformat yaml --logging ./logging.yaml

# Configuration Settings

    twitter:
        polling: true
        polling_interval: 49
        streaming: false
        use_status: true
        use_direct_message: true
        auto_follow: true
        storage: file
        storage_location: $BOT_ROOT/storage/twitter.data
        welcome_message: Thanks for following me, send me a message and I'll try and help

# License Key Settings

    TWITTER_USERNAME = programybot
    TWITTER_CONSUMER_KEY = xxxxxxxxxxxxxxxxxxxxxxxxxxxx
    TWITTER_CONSUMER_SECRET = xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
    TWITTER_ACCESS_TOKEN = xxxxxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
    TWITTER_ACCESS_TOKEN_SECRET = xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Twitter Permissions

```
What type of access does your application need?
Read only
Read and Write << default
Read, Write and Access direct messages << needed!
```

    * [Twitter](./Config_Clients_Twitter)
