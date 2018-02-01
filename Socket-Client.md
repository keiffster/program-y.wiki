Socket Client

```yaml
socket:
  host: 127.0.0.1
  port: 9999
  queue: 5
  debug: true
```

```bash
#! /bin/sh
clear
export PYTHONPATH=../../src:.
python3 ../../src/programy/clients/tcpsocket.py --config ./config.yaml --cformat yaml --logging ./logging.yaml
```

In src\utils\socket_client there is a python script for calling the socket client, the code is
```python
# client.py
import socket
import sys
import json

host =      sys.argv[1]
port =      int(sys.argv[2])
question =  sys.argv[3]
clientid =  sys.argv[4]
max_size =  1024
if len(sys.argv) == 6:
    max_size = sys.argv[5]

payload = {"question": question, "clientid": clientid}
json_data = json.dumps(payload)

# create a socket object
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# connection to hostname on the port.
s.connect((host, port))

s.send(json_data.encode('utf-8'))

# Receive no more than 1024 bytes
received = s.recv(max_size)

s.close()

json_data = json.loads(received.decode('utf-8'))

print("Answer: %s" % json_data['answer'])
```
You can call it with the following script
```bash
#!/usr/bin/env bash
python3 socket_client.py 127.0.0.1 9999 hello 123456789
```