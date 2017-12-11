# Core subproject
The core subproject regroups all the code that is not related in any way to the game and is used across all three servers.
The code present in this folder should be properly tested and documented as it is used in the rest of the project. It contains a few different things:

* networking
* server configuration file
* database connection and database connection pool
* crash reporting
* logging
* thread pool
* a few utilities: a factory, a reverse iterator, a singleton
* a few type traits: isContainer, makeVector, tuple-related functions