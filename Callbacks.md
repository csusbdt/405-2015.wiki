See [old assignment](http://csusbdt.github.io/405-2014/assignments/cb.html).

## Overview

At any given moment, a server program may be required to handle requests from several connecting clients simultaneously. Handling these requests typically requires access to resources through relatively slow file and socket input/output (I/O) streams. We say that server processes are I/O bound because most of the time is spent waiting on I/O operations to complete.

Typically the runtime environment provides I/O operations that block, which means that execution waits until the operation completes before processing continues. Blocking I/O is simpler to understand because the operation completes before control returns from the function. The following is pseudo code that shows how to get a byte from a file input stream.

~~~~
byte b = fileInputStream.readNextByte()
// do something with b
~~~~

Non-blocking I/O involves passing in a callback function to the operation. The following shows in pseudo code how to get a byte of data from a file input stream.

~~~~
define function f(byte b) {
  // do something with b
}
    
fileInputStream.readNextByte(f)
~~~~

Mainstream environments such as PHP, ASP.NET, and Java Servlets use blocking I/O. In these environments, request handlers run in separate threads to handle requests in parallel. If the threads need to access common data, then synchronization techniques are needed.

Node.js provides a single-threaded environment with a non-blocking API. This means that thread synchronization is not needed but callback functions need to be passed into API calls that perform I/O or other long-running activities.

The purpose of this assignment is to better understand how callbacks are used in Javascript.

## Reading

The following code shows how to retrieve data from a server using the HTTP communications protocol. The code illustrates callbacks.

~~~~
var http = require('http');

function onData(chunk) {
        console.log("Got a chunk of data of size " + chunk.length);
}

function onEnd() {
        console.log("Response message received in full.");
}

function onResponse(res) {
        console.log("Response status code: " + res.statusCode);
        res.on('data', onData);
        res.on('end' , onEnd);
}

function onError(e) {
        console.log("Got error: " + e.message);
}

var req = http.get("http://www.google.com/index.html", onResponse);
req.on('error', onError);
~~~~

Study the following documentation to understand the above code.

* http://nodejs.org/api/http.html#http_http_request_options_callback
* http://nodejs.org/api/http.html#http_event_response
* http://nodejs.org/api/http.html#http_http_incomingmessage
* http://nodejs.org/api/stream.html#stream_class_stream_readable

## Anonymous Functions

Javascript allows the use of anonymous functions, which allows you to use a function definition in place of a reference to a function.  The following code shows how to rewrite the program in the previous section so that an anonymous function is used rather than the named function _onResponse_.

~~~~
var http = require('http');

function onData(chunk) {
        console.log("Got a chunk of data of size " + chunk.length);
}

function onEnd() {
        console.log("Response message received in full.");
}

function onError(e) {
        console.log("Got error: " + e.message);
}

var req = http.get("http://www.google.com/index.html", function(res) {
        console.log("Response status code: " + res.statusCode);
        res.on('data', onData);
        res.on('end' , onEnd);
});

req.on('error', onError);
~~~~

As an exercise, refactor the above code so that the functions onData, onEnd and onError are replaced by their anonymous equivalents.  The resulting program should produce the same result.  Place your program in a file named _geturl.js_.  Test your program and debug as needed to get it to run correctly.

