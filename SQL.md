## Overview

The purpose of this assignment is to learn about relational databases and how to use a relational database called [PostgreSQL](http://www.postgresql.org).  See [How to pronounce PostgreSQL?](http://www.postgresql.org/files/postgresql.mp3)

## Assignment Folder

Create a folder named _sql_ for this assignment.
When you have completed this assignment, you should have a single file in this folder
named _examples.sql_.

## Setup

This assignment requires that you have access to a PostgreSQL database. 
Install PostgreSQL and start it.
How you do this depends on your operating system and maybe other factors.

__Under OS X ...__

Download the Postgres.app and copy it into your Applications folder.
Add the following export to ~/.bash_profile;
this will let you easily launch the command line tools inside a terminal window.

    export PATH="/Applications/Postgres93.app/Contents/MacOS/bin:$PATH"

Double click the Postgres.app to start it.
It will run in the background from that point.

__Under Windows ...__

Use the standard installer for Windows.
During installation and setup, select defaults when available.
Leave the username as <em>postgres</em> but you will need to pick a password.
The password is not critical, unless you plan to open up your database to the outside,
so set something easy to remember.
Do not run StackBuilder; exit installation when you reach this point.

To run the PostgreSQL server, run the following from the command line.
Adjust the path to match the location of runpsql.bat in your system.

    "C:\Program Files\PostgreSQL\9.3\scripts\runpsql.bat"

Run the following script in terminal window to set up the environmental variables
to run PostgreSQL commands at the command line.

    "C:\Program Files\PostgreSQL\9.3\pg_env.bat"

__In JB 359 ...__

~~~~
# Download source distribution of postgresql.
cd
git clone https://github.com/postgres/postgres.git postgres-src

# Build and install postgresql.
cd postgres-src
./configure --prefix=$HOME/postgres/
make
make install

# Create the server's data folder.
~/postgres/bin/initdb -D ~/postgres/data/

# Create the gift database.
~/postgres/bin/createdb gift

# Start the postgres server.
~/postgres/bin/postgres -D ~/postgres/data/

# Run the command line client .
~/postgres/bin/psql -h localhost -d gift

# Shutdown the postres server.
~/postgres/bin/pg_ctl  -D ~/postgres/data/ stop 
~~~~

## Study

To become familiar with the SQL language, read [the PostgreSQL documentation](http://www.postgresql.org/docs/9.3/static/index.html).

Find and do a tutorial to learn the basics of SQL using the PostgreSQL database.
The tutorial in 
[the PostgreSQL documentation](http://www.postgresql.org/docs/9.3/static/index.html)
may be sufficient.

The following are the SQL operations needed to complete the assignments in this course.
Make sure that you cover these operations in your research.

* create a table
* delete a table
* insert a new row in a table
* get a row of data using a primary key
* update a row in a table based on a primary key
* delete a row from a table using a primary key

Learn how to perform the above operations from within the psql command line client.

To practice these operations, you need a database to work on.  The following shows how to create a database called _sam_ from the operating system command line.

    createdb sam

Create file ~/405/sql/examples.sql that contains a script that demonstrates the 6 operations listed above.
You should be able to run this script as follows (assuming you created a database named _sam_).

    psql -h localhost -d sam -f examples.sql

## Video

* [Recorded presentation on this assignment](http://youtu.be/mpuvMrbl6Sw)
