If you download Program-Y from Github or install it from PyPi it comes with a very limited Bot, to starting building you own bot, you need something a little meatier. Program-Y has always shipped with a number of fully featured bots, but as the size of the code base has grown, I have taken the decision to move the bots into their own repos. You can find a range of bots

* [Y-Bot](https://github.com/keiffster/y-bot) - Program-Y Primary Bot
* [Servusai](https://github.com/keiffster/servusai-y) - Requires Y-Bot for its grammars
* [Alice2](https://github.com/keiffster/alice2-y) - Alice Grammars convert to AIML 2 and Y-Bot
* [Rosie](https://github.com/keiffster/rosie-y) - AIML 2.x compliant base grammars with Y-Bot support
* [Professor](https://github.com/keiffster/professor-y) - A very knowledge heavy bot

Download one of these bots and use the .sh or .cmd scripts to get your bot running

NOTE: If you clone or download the source for Program-Y directly from Github, don't forget you'll need to set your PYTHONPATH to point to the /src folder of Program-Y before your bot will run.