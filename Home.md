# VERSION IS NEAR !!! ++++++++++++++++++++++++++++++++++++++++++++++
With the release of 0.99.3 I think we are getting into the final stages of v1.0.0 release. This has been a huge effort so thanks to everyone who has, who is and who will contribute to this milestone release. I've spent the last few days going through the documentation and making it as comprehensive as I can. Every Pattern and Template node now has a full description of its use, along with all configuration options, clients, extensions and external services. The final stages will see a more detailed AIML tutorial to get you started.
 ++++++++++++++++++++++++++++++++++++++++++++++

# Artificial Intelligence Markup Language

AIML is an XML language for specifying the contents of a chat robot character. An AIML Interpreter is a program capable of loading and running the bot, and providing the bot’s responses in a chat session with a human user, called the client.

# Background and History

In a previous life I help build a chatbot for an energy company to help answer basic customer questions and a limited number of interactions I was hugely proud of the work myself and the team did, the bot was hugely successfully, saving the company £1000's in customer support costs and was also nominated for a number of awards, once only being beaten by the Intel Team who created Stephen Hawkings voice system at the 2015 V3 Awards

That bot was based on a Python 2.x version of an AIML 1.0 interpreter that I converted to Python 3 and then heavily modified to support a wide range of additional features and capabilities. Most of which have now been added to AIML 2.0 spec. However no one has yet built a fully functional Python 3.x interpreter, hence this project.

Right now it implements about 100% of the AIML spec. This version also supports one additional grammar < extension >, which allows you to call native Python classes, similar in a way that the sraix tag works.

Over time I intend to write a full AIML 2.0 tutorial as well as comprehensive documentation for using this version of program-y

Enjoy and please leave any feedback for me and I'll get back to you. Keiff

For a full tutorial on running, using and developing your own AIML Grammars go to [Getting Started with YBot](./Getting-Started-with-YBot)

If you are interested in the internals and how Y-Bot is constructed then check out the following page [Y-Bot](./Y-Bot)