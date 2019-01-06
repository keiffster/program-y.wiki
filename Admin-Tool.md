The Admin Tool is a useful tool when installing via pip from PyPi. 

To run the admin tool, you can call it directly from the command line with the following 
```bash
python3 -m programy.admin.tool
```

## Command Line Options
To get a list of the available command line options use the 'help' command
```bash
python3 -m programy.admin.tool help

Available commands are:

        help
        list
        download <bot-name>
        install <component>

```


To get a list of the available components to download and/or install use the 'list' command
```bash
python3 -m programy.admin.tool list
Available bots are:

        alice2-y
        professor-y
        rosie-y
        talk-y
        y-bot
        template-y
        traintimes-y

        To download use 'python3 -m programy.admin.tool donwload <bot-name>'

Additional components are:

        textblob

        To install use 'python3 -m programy.admin.tool install <component>'
```

To download a specific bot into the current directory, use the 'download'
```bash
python3 -m programy.admin.tool download [bot-name]
```

To install additional components required for advanced NLP, use the 'install'
```bash
python3 -m programy.admin.tool install [component]
```

NOTE. Program-y now uses TextBlob ( built on NLTK ) for advanced text and sentiment processing. 
To operate effectively TextBlob ( and therefore NLTK ) requires the download of additional data files, therefore
you need to run the following command after initial installation
```bash
python3 -m programy.admin.tool install textblob
```

