## Web Applications

Web applications are distributed systems that are minimally comprised of
browser and server components that communicate using the Hypertext Transport Protocol (HTTP).
In this communication, a Web browser initiates a Transmission Control Protocol (TCP) connection
with the server and then uses HTTP to retrieve the client-side application files,
which include HTML, CSS, Javascript, images and possibly other media files.
It uses these files to construct a user interface referred to as a Web page.

Because HTTP is a request-response protocol, 
data at the server must be requested by the client (browser) in order to be presented to the user.
If the server has information that is relevant to the user,
it needs to wait for the client to request it.
This client-server design complicates Web applications when new information on the server
side is created after the Web page has been loaded.
Traditionally, such new data is retrieved by having the client repeatedly send
messages to check for it, which is a practice wasteful of network resources.
To fix this problem, browsers have recently been adding support for _Web Sockets_,
which provide Web applications with access to persistent, two-way TCP connections
that enable server-side components to push data to the client side without waiting for a client
initiated exchange.  However, to be fair, persistent TCP connections also involve some polling between
the two ends to check that the other side is still listening; however, this overhead is
much smaller than the overhead of client-side polling of the server using HTTP.

In this course, we will not look at Web Sockets.
However, it is helpful to keep in mind the basic division between the client-side and
server-side execution environments when you build Web applications.

## Node.js

This course teaches you how to create Web applications with Node.js,
which is a Javascript-based server-side execution environment.

I chose Node.js for the following reasons:

* Students can focus on learning one language: Javascript.
* Node.js is becoming more widely used.

Node.js programs are very efficient compared to other approaches such as 
  PHP, .NET, Java, Ruby, Python, etc.
* Learning Javascript will increase student employability because it is a language widely used throughout the tech industry.

Here are two recent business articles that discuss HTML5 games.

* [Article on marketing HTML5 games](http://www.photonstorm.com/game-development/business/insert-coin-to-continue-the-html5-game-sponsorship-market)
* [Buy and sell HTML5 game licenses](http://www.marketjs.com/)

It is possible to wrap an HTML5 game into a desktop application.
One approach is to use the open source project [node-webkit](https://github.com/rogerwang/node-webkit).
But we will not cover this in this course.

This course covers the use of the [Phaser](https://github.com/photonstorm/phaser) library.
I chose Phaser for the following reasons.

* The developers of Phaser are focused on mobile browser support as their priority target platform.
* Phaser is being actively developed.
* The documentation and example code are good.
* It's under the MIT open source license.

## How to submit work

In general, each assignment in the course will correspond to a folder in your git repository.
You submit work by pushing this assignment folder into your remote Git repository
and then sending me an email to let me know you are submitting the assignment.

I will keep track of your progress in this course with a 
[grade sheet](https://docs.google.com/spreadsheet/pub?key=0Aq3la2PXzB0YdE1jZWVPNVVSQWlQdzhwdHUxaGlOVUE&single=true&gid=1&output=html),
which has a public view that you can check to see your progress.

## Submitting Your Work

You do not need to submit anything for this assignment.
