# Background
Having worked with AIML for some time, there are a few inefficiencies that can be addressed by the introduction of more complex tags. This wiki page will address these as I come across them and suggest improvements

## Improved storage and lookup for sets and maps
Currently, AIML 2 spec has all sets and maps stored as .txt files and loaded on interpreter startup. There is no way to add to these lists once they are created without first editing the .txt file and then restarting the interpreter. 

The proposal is to introduce a new type of set and map <dset name="setname"> and <dmap name="mapname"> which would store the lists in a database, and allow lookup based on configuration. This would also allow for dynamic editing of lists both by the bot master and potentially by the grammar

