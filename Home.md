Welcome to the osIROSE-new wiki!

This wiki is written to help you get your way around the code base. Remember there is always a [gitter](https://gitter.im/dev-osrose/osIROSE) available where you can ask your questions if the wiki isn't enough.

All of the code is contained in the `src/` folder. The `3rdparty/` folder contains all of the dependencies the whole project needs. The `Database/` folder contains the database schema. the `scripts/` folder contains all of the scripts to install dependencies & compile the project.

The project is separated into multiple simpler sub-projects.
* The core project which holds all of the code non related to the game at all (networking, database, helper functions...)
* The rosecommon project which holds all common code related to the game (components, items...)
* The login server which is responsible for creating & logging in accounts.
* The char server which is responsible for creating, editing, selecting & deleting characters.
* The map server which does everything else.

The client for the game can be downloaded [here](https://drive.google.com/open?id=0Bz7yQ-Ibu-t-elItRUcyZ0VXeTQ). This client needs to be patched with the latest patch that can be found [here](https://github.com/dev-osrose/osIROSE-new/releases). To run the game, there is a start.bat file where you'll have to change the IP address to the server IP. Then run that file.

To create an account, you'll have to use the SQL function `create_account(username, password);` once the database is created. You can also set `createAccountOnFail` to true in the config file, which will create an account when you fail to login the first time. Beware of creating accounts when not properly writing the username/password when logging in. This option should be disabled in production and users should go through a web-based portal instead.

# How can you contribute?
It's really simple! We are trying to replicate the official server for now. This means that the client should perfectly run. One easy thing is to test around, see on the server logs which packet isn't implemented and implement it. Ask on gitter if you don't know what to do :)

TODO : write one page per sub-project.