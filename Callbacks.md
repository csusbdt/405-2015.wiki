See [old assignment](http://csusbdt.github.io/405-2014/assignments/cb.html).

Read:

* http://nodejs.org/api/http.html#http_http_request_options_callback
* http://nodejs.org/api/http.html#http_event_response
* http://nodejs.org/api/http.html#http_http_incomingmessage
* http://nodejs.org/api/stream.html#stream_class_stream_readable

Study:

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
