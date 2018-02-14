[Line Documentation](https://github.com/line/line-bot-sdk-python)

```yaml
line:
  host: 127.0.0.1
  port: 5000
  debug: false
```

```ini
LINE_CHANNEL_SECRET = XXXXX
LINE_ACCESS_TOKEN = XXXXX
```

```bash
#! /bin/sh

clear

export PYTHONPATH=../../src:.

python3 ../../src/programy/clients/line_client.py --config ./config.yaml --cformat yaml --logging ./logging.yaml
```