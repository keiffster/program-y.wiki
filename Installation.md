# Installing Program-Y

Program-Y has been designed from the start to be cross-platform and can be developed and executed on a wide range of platforms, including OSX, Linux and Windows. In addition, there are also specific instructions on how to get Program-Y running on Amazon Web Services lightweight web container, Lightsail.

## Installation from PyPi
  * [Installation with Pip on OSX](./Install_Pip_OSX)
  * [Installation with Pip on Linux](./Install_Pip_Linux)
  * [Installation with Pip on Windows](./Install_Pip_Windows)

## Installation Direct from GitHub
  * [Installation of OSX](./Install_OSX)
  * [Installation of Linux](./Install_Linux)
    * [Installation of Multi Client on AWS Lightsail](./Install_Linux_AWS)
  * [Installation of Windows](./Install_Windows)
    * [Installation of Multi Client on Windows](./Install_Windows_Multi)
  * [Docker](./Install_Docker)
  * [Python Dependencies](./Python_Dependencies)

## Directory Structure (V3)
From V3 onwards the directory structure has changed to allow a more componentised structure of all the various files. If you download V3 from GitHub or download one of the Bots e.g Y-Bot you will see the following structure under your root

* config - Contains various config files for running Bot iin different configuration
* scripts
  * windows - Windows .cmd scripts for running Y-Bot
  * xnix - Linux and Mac OSX .sh scripts for running Y-Bot
* storage
  * categories - All AIML files, divided into sub directories
  * conversations - (optional) Used by the file store engine to persist conversations when enabled
  * debug  - Stores errors and duplicate logs
  * licenses - Store for all license keys
  * lookups - Various lookup tables, normal, denormal, gender, person, person2 etc
  * maps - Hierarchy of all map files
  * nodes - Location for config for pattern and template nodes
  * processing - Location of pre and post-processing configuration
  * properties - Location of properties loaded into brain
  * rdfs - Hierarchy of all RDF files
  * regex - Location of preloaded regexes which form part of the regex node
  * security - Location of all security information
  * sets - Hierarchy of all set files
  * spelling - Location of spelling Corpus files
  * twitter  - Persists the latest twitter direct and tweet ids
  * variables - Persists user-related variables if full conversation is not enabled
