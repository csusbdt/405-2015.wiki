## Overview

The purpose of this assignment is to learn about relational databases and how to use a relational database called [PostgreSQL](http://www.postgresql.org).  See [How to pronounce PostgreSQL?](http://www.postgresql.org/files/postgresql.mp3)

## Assignment Folder

Create a folder named _sql_ for this assignment.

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

## Create Database

After starting the server, run the following in a terminal window to 
create a database named _gift_.

    createdb gift

## Study

To become familiar with the SQL language, read [the PostgreSQL documentation](http://www.postgresql.org/docs/9.3/static/index.html).

Find and do a tutorial to learn the basics of SQL using the PostgreSQL database.
The tutorial in 
[the PostgreSQL documentation](http://www.postgresql.org/docs/9.3/static/index.html)
may be sufficient.

The following are the SQL operations needed to complete the assignments in this course.
Make sure that you cover these operations in your research.

* create a database
* delete a database
* create a table
* insert a new row in a table
* get a row of data using a primary key
* update a row in a table based on a primary key

## Insert Database Documents

In this section, we will practice inserting, replacing and deleting documents from a database named test. Use what you learned in the previous section to create a database named test.

Use the following command to verify that the test database contains no documents.

curl -X GET http://admin:1234@localhost:5984/test/_all_docs

CouchDB stores documents in the form of JSON strings. To see this, consider the following Javascript object.

var obj = { _id: 'a', x: 1 };
Suppose we want to store the current state of this object in the test database. To do this, we need to describe the object using JSON syntax. We can either write the JSON string manually, or we can use the JSON.stringify function to determine it for us. To do this, run the node command line interpreter.

node
Then, enter the following lines.

obj = { _id: 'a', x: 1};
JSON.stringify(obj);
The node command line interpreter displays the value of the expression entered. The value of JSON.stringify(obj); is the following string.

'{"_id":"a","x":1}'
The outer apostrophes are used to show that the value is a string; these are not actually part of the JSON representation of obj.

Use curl as follows to send the JSON representation of obj to the test database. Note that the value for the -d argument needs to be quoted.

curl -X POST http://admin:1234@localhost:5984/test  \
     -H "Content-type: application/json"            \
     -d "{\"_id\":\"a\",\"x\":1}"
Use the following command to verify that the test database contains the document.

curl -X GET http://admin:1234@localhost:5984/test/_all_docs
Insert JSON representations of the following additional Javascript objects.

{ _id: 'b', x: 2 }
{ _id: 'c', y: 1 }
Write a Database Creation Script
When developing an application that relies on a database, it is very useful to have a script that resets the application's database to a specific state. This allows you to test for specific functionality that you may be in the process of developing. It also allows you to easily delete old data that may not be consistent with recent changes to application logic. Create a script file named createdb.bat (if on Windows) or createdb.sh (if on OS X or Linux) that deletes the test database and then recreates it with the empty security object and example documents used in this assignment.

When developing test cases, it is convenient to read JSON documents from files rather than including them directly in the database creation script. Let's see how to do this.

Create a file named d.json with the following contents.

{ "_id": "d", "y": 8 }
Modify your database creation script to insert the contents of d.json into the database. Do this with the following command.

curl -X POST http://admin:1234@localhost:5984/test  \
     -H "Content-type: application/json"            \
     -d @d.json
Verify that your script creates a database that contains documents with ids a through d, and that access to the database is restricted to the server admin user.