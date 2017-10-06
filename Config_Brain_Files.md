# Brain File Configuration Settings
Programy ( and all AIML 2 compliant Bots ) is driven by a number of content files which contains the data and logic required to create a brain. The files sections is where these data and logic files are managed. There are typically 2 types of configuration for files
* Multiple Files. Where configuration needs an unknown number of files, these are specified as a directory, file pattern and flag to search further sub directories under the primary directory.
* Single Files. Where only a known single file is required the configuration option is a full path definition to the file itself.

```yaml
    files:
        aiml:
            files: $BOT_ROOT/aiml
            extension: .aiml
            directories: true
            errors: /tmp/y-bot_errors.txt
            duplicates: /tmp/y-bot_duplicates.txt
            conversation: /tmp/y-bot_conversation.txt
        sets:
            files: $BOT_ROOT/sets
            extension: .txt
            directories: false
        maps:
            files: $BOT_ROOT/maps
            extension: .txt
            directories: false
        denormal: $BOT_ROOT/config/denormal.txt
        normal: $BOT_ROOT/config/normal.txt
        gender: $BOT_ROOT/config/gender.txt
        person: $BOT_ROOT/config/person.txt
        person2: $BOT_ROOT/config/person2.txt
        properties: $BOT_ROOT/config/properties.txt
        variables: $BOIT_ROOT/config/variables.txt
        rdf:
            files:  $BOT_ROOT/rdf
            extension: .txt
            directories: false
        preprocessors: $BOT_ROOT/config/preprocessors.conf
        postprocessors: $BOT_ROOT/config/postprocessors.conf
```

## AIML Files
There are 2 variants of this config, the first loads all aiml files found in the directory specified in the 'files' attribute, and optionally all files containted in all sub directories if 'directories' is true
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>files</td>
    <td>Directory containing aiml files to load</td>
    <td>/user/data/aiml</td>
    <td>.</td>
  </tr>
  <tr>
    <td>extension</td>
    <td>Extension of files to load</td>
    <td>aiml</td>
    <td>aiml</td>
  </tr>
  <tr>
    <td>directories</td>
    <td>Recursively search and load all aiml files in sub folders of the main folder specified in 'directories'</td>
    <td>true</td>
    <td>true</td>
  </tr>
  <tr>
    <td>errors</td>
    <td>Path to a file to write all errors as they are found</td>
    <td>/usr/data/errors.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>duplicates</td>
    <td>Path to a file to write all duplicates as they are found</td>
    <td>/usr/data/errors.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>conversation</td>
    <td>Path to a file to write all question/response pairs as they are asked and responded to</td>
    <td>/tmp/converation.txt</td>
    <td>None</td>
  </tr>
</table>

The alternative is to load a single aiml file by using the 'file' attribute ( note the missing 's' ). In this case directories and extension are ignored and the 'file' attribute must refer to a valid aiml file
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>file</td>
    <td>Full path to a single aiml file to load</td>
    <td>/usr/data/aiml/animal.aiml</td>
    <td>None</td>
  </tr>
</table>

This will change the configuration options to look like, adding the file option and dropping extension and directories as they are no longer relevant in this context

```yaml
    files:
        aiml:
            file: $BOT_ROOT/aiml/animal.aiml
            errors: /tmp/y-bot_errors.txt
            duplicates: /tmp/y-bot_duplicates.txt
            conversation: /tmp/y-bot_conversation.txt
```

There is also alternative configuration for errors, duplicates and conversation which allow the file type and encoding to be specified. For each of these options, the path to a single file can be replaced with

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>file</td>
    <td>Path to specific file to store the data</td>
    <td>/tmp/errors.csv</td>
    <td>None</td>
  </tr>
  <tr>
    <td>format</td>
    <td>Format of file</td>
    <td>[txt|csv]</td>
    <td>txt</td>
  </tr>
  <tr>
    <td>encoding</td>
    <td>File encoding format</td>
    <td>utf-8</td>
    <td>utf-8</td>
  </tr>
  <tr>
    <td>delete_on_start</td>
    <td>Delete the file on system start up, allowing new clean file to be used</td>
    <td>[True|False]</td>
    <td>False</td>
  </tr>
</table>

This changes the configuration to look like 

```yaml
    files:
        aiml:
            files: $BOT_ROOT/aiml
            extension: .aiml
            directories: true
            errors:
              file: /tmp/y-bot_errors.csv
              format: csv
              encoding: utf-8
              delete_on_start: true
            duplicates:
              file: /tmp/y-bot_duplicates.csv
              format: csv
              encoding: utf-8
              delete_on_start: true
            conversation:
              file: /tmp/y-bot-conversation.csv
              format: csv
              delete_on_start: true
 ```

## Set Files
Set files are used by the 'set' tag. The name of the file (minus the extension) becomes the name of the set. For example animals.txt, creates a set called 'animals' made up of all the animals listed in the file. This would then be used in a pattern node as follows
```xml
<pattern>
   What is * <set name="animals" />
</pattern>
```

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>files</td>
    <td>Directories containing all set files</td>
    <td>$BOT/sets</td>
    <td>None</td>
  </tr>
  <tr>
    <td>extension</td>
    <td>Extension of the files to load, useful for ignoring some files without having the move them out of the directory</td>
    <td>txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>directories</td>
    <td>Flag to tell the bot to search sub directories under primary directory specified in 'files'</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
</table>

## Map Files
Map files are used by the 'map' tag. The name of the file (minus the extension) becomes the name of the map. For example opposite.txt, creates a set called 'opposite' made up of all the opposite mappings in the file. This would then be used in a template node as follows
```xml
<template>
   The opposite of <star /> is <map name="opposite" /><star/></map>
</template>
```

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>files</td>
    <td>Directories containing all set files</td>
    <td>$BOT/sets</td>
    <td>None</td>
  </tr>
  <tr>
    <td>extension</td>
    <td>Extension of the files to load, useful for ignoring some files without having the move them out of the directory</td>
    <td>txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>directories</td>
    <td>Flag to tell the bot to search sub directories under primary directory specified in 'files'</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
</table>

## RDF Files
RDF files are used by the rdf tags 'addtriple', 'deletetriple', 'select' and 'uniq'. RDF files specify a triple Subject -> Predicate -> Object mapping

NOTE: An older version of the files uses the 'triples' setting defined below. This is retained for legacy reasons and you should move to this setting. Triples will be depricated in a future release

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>files</td>
    <td>Directories containing all rdf files</td>
    <td>$BOT/sets</td>
    <td>None</td>
  </tr>
  <tr>
    <td>extension</td>
    <td>Extension of the files to load, useful for ignoring some files without having the move them out of the directory</td>
    <td>txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>directories</td>
    <td>Flag to tell the bot to search sub directories under primary directory specified in 'files'</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
</table>

## Substitution Files
There is a range of substitution files which each map to its own template tag. These all work in the same way, in that the tag converts the content of the tag to a new format based on the rules implicit in the definition of the substitution. For example, the gender tag and associated file change then gender of the statement, while person2 can be used convert phrases such as "I was" to "he or she was"

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>denormal</td>
    <td>Full system path to the list of values to be handled by the 'denormal' tag</td>
    <td>$BOT/config/denomal.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>normal</td>
    <td>Full system path to the list of values to be handled by the 'normal' tag</td>
    <td>$BOT/config/nomal.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>gender</td>
    <td>Full system path to the list of values to be handled by the 'gender' tag</td>
    <td>$BOT/config/gender.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>person</td>
    <td>Full system path to the list of values to be handled by the 'person' tag</td>
    <td>$BOT/config/person.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>person2</td>
    <td>Full system path to the list of values to be handled by the 'person2' tag</td>
    <td>$BOT/config/person2.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>properties</td>
    <td>Full system path to the list of values to be handled by the 'get' tag</td>
    <td>$BOT/config/properties.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>variables</td>
    <td>When a new client is identified, their conversation variables ( accessible as `name='xx'` ) are loaded. Useful to set initial conditions that can change as the conversation unfolds. E.g Login, mood etc </td>
    <td>$BOT/config/variables.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>triples</td>
    <td>Full system path to the list of values to be handled by the rdf tags 'addtriple', 'deletetriple' 'select' and 'uniq'. NOTE: This setting will be depricated in a future release. Please see the section above 'RDF Files' for the appropriate config settings going forward.</td>
    <td>$BOT/config/triples.txt</td>
    <td>None</td>
  </tr>
</table>

## Processor Files
Pre and Post processors are used to transform the text before and after a question is asked. These are used for formatting the text ready for processing or display, removing any ambiguous information such as punctuation etc.
* Pre Processor - Executed on the raw text the user inputs before it is passed to the brain for parsing.
* Post Processor - Executed as the last step on the response from the bot before it is displayed to the user
Processors can be chained together. The order of the chain is defined as the order they are specified in the file

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>preprocessors</td>
    <td>Full system path to the file containing the list of Python defined pre processors</td>
    <td>$BOT/config/preprocessors.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>postprocessors</td>
    <td>Full system path to the file containing the list of Python defined post processors</td>
    <td>$BOT/config/postprocessors.txt</td>
    <td>None</td>
  </tr>
</table>
