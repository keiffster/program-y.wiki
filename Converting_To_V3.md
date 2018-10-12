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
```
## Storage Folder

