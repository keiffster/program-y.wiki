Version 3 introduces a completely new storage system. Prior to this version, all data was stored in text files on the local bot file system. This is the standard for most Chatbots, however, Program-Y now allows you to store your data in a number of storage engines, specifically

  * [File](./Storage_File) - Stores all data as files on the file system
  * [SQL](./Storage_SQL) - Stores all data in a series of SQL tables
  * [Mongo](./Storage_Mongo) - Stores all data as a series of JSON documents
  * [Redis](./Storage_Redis) - Used to cache user properties only
  * [Logger](./Storage_Logger) - Allows conversations to be written to system log files

Some engines such as File, SQL and Mongo allow all data to be stored in them, while others such as Redis or Logger only allow a specific data type. See each storage type for what it can store.

Each engine ships with scripts and tools to allow you to upload your text-based files into their respective storage engines. See each engine for details of how this works