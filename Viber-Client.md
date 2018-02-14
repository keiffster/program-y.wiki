[Viber Documentation](https://developers.viber.com/docs/api/python-bot-api/)

```yaml
viber:
  name: Servusai
  avatar: http://viber.com/avatar.jpg
```

```ini
VIBER_TOKEN = XXXXX
```

```bash
#! /bin/sh

clear

export PYTHONPATH=../../src:.

python3 ../../src/programy/clients/viber_client.py --config ./config.yaml --cformat yaml --logging ./logging.yaml
```