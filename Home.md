JavaScript is everywhere. However, the language has been in the wars over the years. 
Oft derided for security concerns, its ‘amateur’ web designer following and for ‘borrowing’ its name from the beefier brew that is Java itself, it has been a rough 19 years or so. 

Despite all this, JavaScript is still on every 'predictions for 2014 in tech' alert (yes, still they come!) currently doing the rounds. Are they trying to tell us that a coming of age is nigh? 

We could suggest that things have changed due to the kinship this interpreted programming language shares with the pages of the web. This relationship is (arguably) a sort of self-perpetuating positive publicity vehicle. 

JavaScript has also done well in the server room now that we have Node.js (basically server-side JavaScript) championing its ability to handle event-based server execution procedures, for all the goodness they bring. 

ninjaDB – what is it? 
ninjaDB is tiny Java-project. A mashup between Jetty server and the Nashorn javascript engine. So it brings you the best of both worlds: A programmable JavaScript servlet environment with the same qualities you expect from enterprise grade server. 

This is what you get: 

* Scalability
* Resilience
* Threading
* Avoiding the “callback hell”
* Blocked / Non-blocked programming model
* Reusing Java libraries


And you get even more: The very webserver core it self is configured and dynamically programmed by JavaScript. So with ninjaDB you will have a similar environment to node.js but running within java. Why not just use node.js? We do all the time and node.js is great for a lot of applications, however there is a few areas where it comes to court, namely the exact same reasons we made ninjaDB: 

* Scalability:
* Resilience:
* Lack of threading:
* The callback hell:
* Blocked programming model:
* The lack of reusing Java libraries:


And by the way: You can also use ninjaDB to run node.js applications in this scalable and resilient environment by using the build in FastCGI servlet.

So ninjaDB is not an alternative to node.js but rather a companion.