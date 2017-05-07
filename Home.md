Welcome to the osIROSE-new wiki!

This wiki is written to help you get your way around the code base. Remember there is always a (gitter)[https://gitter.im/dev-osrose/osIROSE] available where you can ask your questions if the wiki isn't enough.

All of the code is contained in the `src/` folder. The `tools/` folder contains all of the dependencies the whole project needs. The `Database/` folder contains the database schema. the `ci/` folder contains all of the scripts to install dependencies & compile the project.

The project is separated into multiple simpler sub-projects.
* The code project which holds all of the code non related to the game at all (networking, database, helper functions...)
* The rosecommon project which holds all common code related to the game (components, items...)
* The login server which is responsible for creating & logging in accounts.
* The char server which is responsible for creating, editing, selecting & deleting characters.
* The map server which does everything else.

TODO : write one page per sub-project.