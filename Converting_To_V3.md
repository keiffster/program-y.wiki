The biggest change is the directory structure for all files. This has been designed to support the various storage mechanisms now in place. Typically this means moving all you files from what was called 'config' folder to a more appropriately named 'storage' folder and associated sub folders. 

# Directory Structure
V3 standardises the directory structure along the following lines
* config - All configuration files
  * windows - All windows configuration files
  * xnix - All Linux and OSX configuration files
* scripts - All startup script files
  * windows - All windows scripts
  * xnix - All Linux and OSX scripts
* storage - All data files loaded by the brain, see sub seciton below

This should then look something like the following
```
\Bot
    \config
         \windows
         \xnix
              \config.yaml
              \logging.yaml
    \scripts
         \windows
         \xnix
              \console.sh
    \storage
         \categories
         \conversations
         \debug
         \lookups
         \nodes
         \processing
         \properties
         \spelling
         \sets
         \maps
         \rdfs
```
## Storage Folder

### categories
Copy all .aiml files into this folder. This is typically as simple as renaming 'aiml' folder to categories and copying to the 'categories' subfolder of storage.

### conversations
The system creates this folder automatically if it does not exist. It then uses this to store all conversations if the file option is chosen in the storage configuration.

### debug
Another system created folder which is then used to store errors.txt and duplicates.txt when the bot loads the AIML files.

### lookups
Move normal.txt, denormal.txt, person.txt, person2.txt and gender.txt into this folder.

### nodes
Move pattern_nodes.conf and template_nodes.conf into this folder.

### processing
Move postprocessing.conf and preprocessing.conf into this folder.

### properties
Move properties.txt and defaults.txt into this folder. Also you may need to rename default-variables.txt to defauts.txt if you have used an older version.

### spelling
Move corpus.txt if you are configured to use the Norvig spelling checked.

### sets
As simple as moving the 'sets' folder into the 'storage' folder.

### maps
As simple as moving the 'maps' folder into the 'storage' folder.

### rdfs
Can be as simple as moving the 'rdfs' folder into the 'storage' folder. However older systems stored all RDF entities into a single file called triples.txt. If this is the case, create the 'rdfs' folder move triples.txt into it.

## Configuration File
The configuration file is the biggest change for people upgrading to V3, the new structure can be found in [File Storage Configuration](./Storage_File)

