Writing an MMORPG is a daunting task. Some might even say it is an absurd one to tackle. And they would be right, MMORPGs nowadays are millions of lines of code, hundreds of assets (3D, music, 2D, particles and more). Because we have a limited number of hours and people, we had to choose what to (re)write and what to take off the shelf. We chose a number of libraries to help us move faster and get more tangible results.

# Configuru and visit_struct
When we started designing the project, we had to choose how the config file would be represented on disk. We wanted something human readable, but still easy enough to parse. We had multiple possibilities, among them a simple text file with one entry per line, a custom format, a sql table (or sql-lite), a .config file, XML, and JSON. We decided to use JSON because it was the simplest one to implement (using a library) and a simple one to read and modify as a human. We were looking for header-only libraries to make the integration simpler, thus Configuru was selected. Still maintained and on github, it was a pretty good fit for our use case. We did not need its parsing speed but the ease of use was a major plus for us. As our config file grew, we started to have a lot of code to allocate the JSON data to our own structs. That's why we decided to use visit_struct, to make the config file and the rest of the code verifiable at compile time. Visit_struct is a library that makes your structures visitable. This means that you can loop over the data members or access them in a dictionary-like fashion. This allowed us to automatically create the JSON config file from our structs and populate them with the data from the file. The code for it is in core.

# Asio
We decided early on that we would not use boost. Simply because it is huge and we would not use most of it. We however like their networking library - asio - and use it as a standalone in our project. That and a thread pool make our networking code event oriented. Sending and receiving become events that are enqueued in the thread pool and executed in a timely fashion. The received data is then enqueued in a job queue in the correct map to be executed at a later stage. The code for it is in core.

# cxxopts
Parsing in general is hard. Parsing the command like is also hard, and it doesn't really help with making a server. It is required and facilitates its usage, but it is not vital. cxxopts was a good library in C++11 that could do it for us. The code for it is in the main.cpp of each subproject.

# sol2
Early on we wanted to script the server using lua. In modern C++14 if possible. That's sol2. We use that code in rosecommon, in the `ItemApi` and the `EntityApi` classes. We also use it in the map server, in the `LuaSystem` class and the `LoadScript` class. The system and the other class load up the scripts (from the database and files respectively) and assign them to the entities/items.

# spdlog
Logging is really important during development but also during normal operations. It helps finding cheaters and hackers, but it also helps if there is a bug or a crash. Thus we decided to use a library that was versatile. It should be able to log in console, but also in a file and in a database. The code is in core and main.cpp for setup. We use it everywhere for the actual logging.

# sqlpp11, sqlpp11-mysqlconnector, and date
Using SQL is a mess. It's a string only request that is sent over the network to a server. We didn't want to have raw SQL requests everywhere, because it is prone to bugs and errors, but we didn't want to have fixed requests either. Prepared requests on the server would be faster, but a lot more constraining for us. That's why we went with sqlpp11, which gives us the flexibility of raw SQL requests but with a compile-time correctness verification, at a cost of compilation time. There is a connection cache in core that caches the connections (So we can have multiple connections at the same time but we keep them open for speed). The actual queries are in the logic code.

# Breakpad
We are doing an open source project. As such, our code base will get to run on multiple different hardware and software, and it might crash. To be able to debug the crash, we need the stack trace and the logs at the moment of the crash. The logs can be copied by the person who was using it, but not many people know how to get a core dump of the crash. This is why we added breakpad. This automatically creates a mini core dump when required and people can send it to us.

# Google test and GMock
For unit testing.

# entityX
TODO