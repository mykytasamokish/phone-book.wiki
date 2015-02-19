Welcome to the phone-book wiki!

I am going to tell you, why I chose [PostgreSQL](http://www.postgresql.org/) and what were my first steps into it. I believe in the fact, that **Open source software rules and will always rule the crazy little thing called IT**, it is made with the passion not to sell it as fast as it is only possible, but to make one software, which is capable of satisfying everyone's needs.

The installation process depends on what operating system you have:
 * [Windows](https://wiki.postgresql.org/wiki/Running_%26_Installing_PostgreSQL_On_Native_Windows)
 * [Linux/Ubuntu](https://help.ubuntu.com/community/PostgreSQL)
 * [Debian](https://wiki.debian.org/PostgreSql)
 * [MacOS](http://www.russbrooks.com/2010/11/25/install-postgresql-9-on-os-x)

### PostgreSQL. **Getting Started**

PostgreSQL uses the so-called *a client/server model*. Its session consists of the following programs:
 * A server process, which manages the database files, accepts connections to the database from client applications, and performs database actions of behalf of the clients. (**Thing-to-know: the database server program is called _postgres_**).
 * Frontend application that wants to perform database operations.

The PostgreSQL server can handle multiple concurrent connections from clients. To achieve this, it starts _"forks"_ a new process for each connection.

# Creating a [database](https://en.wikipedia.org/wiki/Database)

To create a __new database__, in this example called _mydb_, you the following command:
 
`$ createdb mydb`

IF you see a message similar to:

`createdb: command not found`

THEN PostgreSQL was not installed properly. Either it was not installed at all, or your shell's search __PATH__ was not set to include it. __[Solution](http://postgresql.nabble.com/Where-is-createdb-td5730350.html)__.

ELSE IF this produces no response, then this step was successful. So, go on!

You can also create databases with other names. PSQL allows you to create any number of databases at a given site. Database name __must__ have an __alphabetic first character and are limited to 63 bytes in length__.

IF you do not want to use you database anymore, you can remove it:

`$ dropdb mydb`

More information about these functions can be found here: [createdb](http://www.postgresql.org/docs/9.4/static/app-createdb.html), [dropdb](http://www.postgresql.org/docs/9.4/static/app-dropdb.html)

In my opinion, it is the way easier to manage database via _development platforms_. The most popular one is [pgAdmin](http://www.pgadmin.org/index.php). It is a comprehensive PSQL database design and management system for Unix and Windows systems. It is freely available under the terms of [The PostgreSQL Licence](http://www.pgadmin.org/docs/dev/licence.html#licence). It is designed to answer the needs of all users. Instructions of how to use it can be [found here](http://www.pgadmin.org/docs/dev/index.html). 

Who is not interested in development platforms, can [access a database via command line (or terminal)](http://www.postgresql.org/docs/9.4/static/tutorial-accessdb.html)

 ## Introduction

This is an overview of how to use SQL to perform single operations. __This is not a complete tutorial on SQL__. There are [numerous books](http://www.postgresql.org/docs/9.4/static/biblio.html#DATE97) what help you to get into it.

You can find the examples in the PSQL source distribution in the directory `src/tutorial`. To use those files, first change to that directory and run make:

`$ cd ..../src/tutorial`

`$ make`

This creates the scripts and compiles the C files containing user-defined functions and types. Then, to start the tutorial, do the following:

`$ cd ..../tutorial`

`$ psql -s mydb`

`...`

`mydb=> \i basics.sql`

The `\i` command reads in commands from the specified file. `psql -s` option puts you in single step mode which pauses before sending each statement to the server. The commands used in this section are in the file `basics.sql`


The above information was taken from various sources, mostly from <http://www.postgresql.org/docs/9.4/static/index.html>

I am finishing ___Getting started___ section and about to start explaining, how did I connect PostgreSQL database to my project.

## How To...

To run this Java project, I used [Intellij IDEA](https://www.jetbrains.com/idea/features/) Java IDE and [Maven](http://maven.apache.org/) project management tool.

In __Intellij IDEA__ I [connected](https://confluence.jetbrains.com/display/IntelliJIDEA/Connect+to+a+Database) to a database and then created a class called `DBStorage.java` by means of <http://www.mkyong.com/tutorials/jdbc-tutorials/>. I found it very useful, because it is written in a simple, but correct manner with none of unnecessary information - and also helps to find out how the good code should look like :smile:

The most useful java tutorial is, of course, [Oracle java tutorial](http://docs.oracle.com/javase/tutorial/)

I use it only with educational purpose and am not trying to steal someone's bright thoughts. I share this just trying to spread it more, than it is now.