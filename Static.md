## Overview

This purpose of this assignment is to show how to use the Node Package Manager (npm) to install a public module and use the module to simplify your server code.

## Assignment Folder

Create folder ~/405/static to store the files you create for this assignment.  Note that you will also indirectly create folder ~/405/node_modules as a result of running npm as explained below.

The static folder will contain the following files and folder when you have completed this assignment.

* main.js
* message.js
* request.js
* response.js
* static (a folder)

The static folder will contain the following files.

* index.html
* image.png
* _any other static resources that you add to your application_

As a starting point, these files can be copied over from the caching assignment.
Rename app.html to index.html.

## Instructions

Install [st](https://github.com/isaacs/st) into the root folder of your repository.  Use the following steps from a terminal window.

    cd ~/405
    npm install st

The above command will create a folder named _node\_modules_ to store modules that are retrieved through npm. 
When you run node from within ~/405/static, it will search upward to find the st module stored at ~/405/node_modules/st.

Modify main.js so that requests for static files are handled by st and requests for /message
are still handled by your message module.  
St is documented in a README.md file in its source code repository;
you should refer to this to solve this problem.

Make sure that your solution only relies on st and does not rely on any other module.
In particular, do not use express.

