The purpose of this assignment is to improve your understanding of type coercion in Javascript and the assert module in Nodejs.

[A good source of information about Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) is available through the Mozilla Developer Network.

Javascript typically runs inside a browser. Inside this runtime environment, programs can access functionality defined as part of the Javascript language and additional functionality provided by the browser. For example, _Error_ is a constructor function that is part of the Javascript language, however _XMLHttpRequest_ is a constructor function that is not part of the language but provided by the application programming interface (API) of browsers.

Similar to browsers, Node.js is an execution environment for programs written in Javascript. However, it offers an API that is different than the one offered by browsers.

The additional functionality of Node.js supports the construction of command line programs in general and servers in particular. Some of this functionality is provided through names in global or module scope. Read [Globals](http://nodejs.org/api/globals.html) for more information.

In Javascript, objects in global scope are attributes of a global object. In browsers, a reference to the global object is obtained through the name _window_; in Node.js, it is accessed through the name _global_.

Outside of global scope, much of the additional functionality provided by Node.js can be accessed through predefined modules. Modules are just Javascript objects, but you might want to think of them as static classes, singleton classes, packages, or namespaces from other languages.

When you write Node.js programs, you will organize your code into modules. The module with a program's entry point is provided on the command line when you run Node.js. For example, suppose you have a file named main.js in the current directory; then you run this as a module with the following command.

    node main

When programs get big, you need to divide the code into separate modules. When one module needs to access the state or functionality of another module, you use a Node.js global function named _require_ to obtain a reference to it. As an example, suppose your program is divided into 2 files main.js and util.js. Inside the main module you can get a reference to the util module as follows.

    var util = require('./util');

This assignment makes use of the Node.js assert module. To use this module, you need to require it as follows.

    var assert = require('assert');

If you pass a true value to assert nothing happens; if you pass a false value, execution terminates with a failed assertion message. For example, the following program will terminate with a failed assertion message.

    assert(2 + 2 === 5);  // generates failed assertion message

The following program will terminate with no message.

    var assert = require('assert');
    assert(2 + 2 === 4);  // no message

