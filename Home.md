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

# Outstanding Work
* Support for <html> tags
* Wrap every resolve method in try/catch and return "" if error
* All parameters should check that the type passed in is either
  * TemplateNode
  * PatternNode
* Config xml, yaml and json do not handle missing values
  * Need a better option for default values and mandatory values
* Package core code for [PyPy](http://peterdowns.com/posts/first-time-with-pypi.html)
* [Web Chat](https://code.tutsplus.com/tutorials/how-to-create-a-simple-web-based-chat-application--net-5931)
* External Clients
  * [Twitter via Tweepy](https://github.com/tweepy/tweepy)
  * Facebook Messenger
  * Twilio (SMS)
  * Slack
  * Whatsapp

# External Services:
* [Wikipedia](https://pypi.python.org/pypi/wikipedia/)
* [Pannou](https://market.mashape.com/pannous) 
* [Pandora](https://developer.pandorabots.com/faq#ten)
* Weather
  * [Open Weather](http://openweathermap.org/)
  * [Met Office](https://pypi.python.org/pypi/MetOffer)
  * [Yahoo Weather](https://pypi.python.org/pypi/yweather/)
  * [World Weather Online](https://developer.worldweatheronline.com/api/default.aspx)


