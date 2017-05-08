# Latest News
Program-Y edges closer to 1.0.0 release. As more of you use it and push the boundaries of use, I am feeling more confident that I have something I always wanted to have since building an AIML 1.0 version a few years ago. Thanks to everyone who has contributed to it so far. Time to start spending more time on building [Y-Bot](./Y-Bot)

# Welcome to the program-y wiki!
This page generally contains the most up to date information on the development of program-y. 

# Artificial Intelligence Markup Language

AIML is an XML language for specifying the contents of a chat robot character. An AIML Interpreter is a program capable of loading and running the bot, and providing the bot’s responses in a chat session with a human user, called the client.

# Background and History

In a previous life I help build a chat bot for an energy company to help answer basic customer questions and a limited number of interactions I was hugely proud of the work myself and the team did, the bot was hugely successfuly, saving the company £1000's in customer support costs and was also nominated for a number of awards, once only being beaten by the Intel Team who created Stephen Hawkings voice system at the 2015 V3 Awards

That bot was based on a Python 2.x version of an AIML 1.0 interpreter that I converted to Python 3 and then heavily modified to support a wide range of additional featurea and capabillities. Most of which have now been added to AIML 2.0 spec. However no one has yet built a fully functional Python 3.x interpreter, hence this project.

Right now it implements about 100% of the AIML spec. This version also supports one additional grammar < extension >, which allows you to call native Python classes, similar in a way that the sraix tag works.

Overtime I intend to write a full AIML 2.0 tutorial as well as comprehensive documentation for using this version of program-y

Enjoy and please leave any feedback for me and I'll get back to you. Keiff


# AIML References
* [AIML 2.0 Specification](https://docs.google.com/document/d/1wNT25hJRyupcG51aO89UcQEiG-HkXRXusukADpFnDs4/pub) 
* [AIML Reference](http://docs.pandorabots.com/about/)
* [Chatbots.org](https://www.chatbots.org/)

# Sources of AIML Knowledge Files
* [AIML Foundation Set](https://code.google.com/archive/p/aiml-en-us-foundation-alice/)
* [AIML Annotated Files](http://www.alicebot.org/aiml/aaa/)
* [Square Bear](http://www.square-bear.co.uk/aiml/)
* [Alicebot](http://www.square-bear.co.uk/aiml/)
* [Bot Libre](http://botlibre.com/script?category=AIML)

# Getting Started

There are a number of ways to get started with Program-Y depending upon you experience of Python 3.x, Chatbots, AIML etc

* <a href="https://github.com/keiffster/program-y/zipball/master" class="btn">Download .zip</a>
* <a href="https://github.com/keiffster/program-y/tarball/master" class="btn">Download .tar.gz</a>
* Take a clone from github ( https://github.com/keiffster/program-y.git ) and modify the code yourself 

Which every option you choose you end up with Program-Y installed on your file system. There are 3 top level folders to know about

* /bots - Contains a number of bots, all of which can be loaded by using the supplied scripts. To start check out Ybot which is the one I personally maintain and use to build extensions and grammars
* /docs - Github HTML root page, I doubt you'll ever need to work about this
* /src - The source code and unit tests for Program-Y

For a full tutorial on running, using and developing your own AIML Grammars go to [Getting Started with YBot](./Getting-Started-with-YBot)

If you are interested in the internals and how Y-Bot is constructed then check out the following page [Y-Bot](./Y-Bot)