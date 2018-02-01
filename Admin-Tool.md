The Admin Tool is a useful tool when installing via pip from PyPi. It can create a complete empty Program-y AIML Project with a basic AIML Grammar ( which says 'Hello' only ) and all the neccassary folders set up along with a shell or command script to start the bot running.

To run the admin tool, you can call it directly from the command line with the following 
```bash
python3 programy.admin.admin.AdminTool
```

## Command Line Options
Admin Tool takes a number of command line options which control what it creates and the format ( i.e shell or cmd script depending upon operating system etc )

* --create. What to create. Options are 'app' and 'script'
* --location. Destination for new structure
* --replace. Replace current structure
* --default. Create default files
* --app. Type of app to create. Otions are 'console', 'webchat', 'rest', 'xmpp', 'twitter' and 'socket'
* --os. Type of os to support. Options are 'unix' and 'windows'
* --path. Add PYTHONPATH to script
