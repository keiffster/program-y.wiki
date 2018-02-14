[Twilio Documentation](https://www.twilio.com/docs/quickstart/python/sms#sign-up-for-twilio-and-get-a-phone-number)

```yaml
twilio:
  host: 127.0.0.1
  port: 5000
  debug: false
```

```ini
TWILIO_ACCOUNT_SID = AC5a29c358a204df93efdc0eafbe9d98ff
TWILIO_AUTH_TOKEN = 624dba32525be7a8063a7ccccd26c595
TWILIO_FROM_NUMBER = +441315105590
```

```bash
#! /bin/sh

clear

export PYTHONPATH=../../src:.

python3 ../../src/programy/clients/twilio_client.py --config ./config.yaml --cformat yaml --logging ./logging.yaml
```