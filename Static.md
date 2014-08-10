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

## Instructions

Install [st](https://github.com/isaacs/st) into the root folder of your repository.  Use the following steps from a terminal window.

    cd ~/405
    npm install st

The above command will create a folder named _node\_modules_ to store modules that are retrieved through npm. 
When you run node from within ~/405/static, it will search upward to find the st module stored at ~/405/node_modules/st.

