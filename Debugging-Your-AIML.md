Once you start creating AIML files there are a number of configuration options that will help you when things are not working like you think they should

# Logging

# Dump Parse Tree To File
The dump_to_file option in the 'brain' section of the configuration option tells the program to output the entire parse tree once it has been loaded. This will write a text version of the tree showing all the hierachy and all the nodes as they are stored in memory. 

```
brain:
    dump_to_file: /tmp/alice2_braintree.txt
```
This option takes the full path of the file in which you want to write the contents. The file is rewritten every time the program executes, so you always have the latest tree.

For more details and explanation see [The Brain Tree](./The-Brain-Tree)

# Errors
As the program parses you AIML, it may come across invalid xml or invalid AIML definitions. As describe above in logging these are output to the log file, however in Debug mode, Program-Y can generate quite a lot of logging. Therefore by setting the 'errors' option of the 'aiml' section of the 'files' section of 'brain' configuration as shown below, Program-Y will write each AIML error to this file along with the filename and the approx line number on the file where the error occurs
```
brain:
    files:
        aiml:
             errors: /tmp/alice2_errors.txt
             duplicates: /tmp/alice2_duplicates.txt
```
The setting is a full path to the file you want errors written to. The contents of the file will look like the following snapshot
```
Error, unsupported random child tag: search in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/personality.aiml] at [line(1676), column(0)]
Error, invalid get in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/rsvp.aiml] at [line(34), column(69)]
Error, invalid get in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/rsvp.aiml] at [line(48), column(69)]
Error, oob not implemented yet! in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/sraix.aiml] at [line(74), column(134)]
Error, oob not implemented yet! in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/sraix.aiml] at [line(82), column(65)]
Error, unsupported random child tag: eval in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/train.aiml] at [line(286), column(55)]
Error, invalid get in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/triple.aiml] at [line(62), column(71)]
Error, invalid get in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/triple.aiml] at [line(77), column(76)]
```

# Duplicates
One of the most frustrating parts of creating grammars is when you don't get the answer you are expecting. If you are importing grammars from other sources, then it's possible that you can end up with duplicate questions resulting in different answers. Program-Y will create the necessary parse subtree the first time it parses a question, subsequent times the parsing leads to the same end node and a template exists at that node, the new subtree is thrown away and a duplicate warning is raised.  You can capture these duplicates in a single file by setting the 'duplicates' option of the 'aiml' section of the 'files' section of 'brain' configuration as shown below, Program-Y will write each duplicate grammar to this file each time it finds one
```
brain:
    files:
        aiml:
             duplicates: /tmp/alice2_duplicates.txt
```
The setting is a full path to the file you want duplicates written to. The contents of the file will look like the following snapshot
```
Dupicate grammar tree found [None] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/knowledge.aiml]
Dupicate grammar tree found [None] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/knowledge.aiml]
Dupicate grammar tree found [SEND TEXT MESSAGE TO *] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/reductions2.aiml]
Dupicate grammar tree found [JOKE] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/sraix_combine.aiml]
Dupicate grammar tree found [LIMERICK] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/sraix_combine.aiml]
Dupicate grammar tree found [I ] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/train.aiml]
Dupicate grammar tree found [I AM ] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/train.aiml]
Dupicate grammar tree found [None] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/train.aiml]
Dupicate grammar tree found [None] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/alice2/train.aiml]
Dupicate grammar tree found [WATER IS WET] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/professor/professor.0001.aiml]
Dupicate grammar tree found [WAS JOHN F KENNEDY ASSASINATED] in [/Users/keithsterling/Documents/Development/Python/Projects/AIML/program-y/bots/alice2/aiml/professor/professor.0001.aiml]
```

# Example Configuration
Example configuration file with these options is shown below

```
brain:

    supress_warnings: true

    allow_system_aiml: true
    allow_learn_aiml: true
    allow_learnf_aiml: true

    dump_to_file: /tmp/alice2_braintree.txt

    files:
        aiml:
             files: $BOT_ROOT/aiml
             #file: $BOT_ROOT/aiml/professor/professor.0001.aiml
             extension: .aiml
             directories: true
             errors: /tmp/alice2_errors.txt
             duplicates: /tmp/alice2_duplicates.txt
```

