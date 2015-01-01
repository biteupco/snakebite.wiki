# Snakebite

backend server for Benri, primarily built with the [Falcon framework](https://github.com/racker/falcon/). 

Fueled by [snakebites](http://en.wikipedia.org/wiki/Snakebite_(drink)), and cheap [Happoshu](http://en.wikipedia.org/wiki/Happoshu)


## Notes on Specification

- Snakebite will be a RESTful API server, built with the best practices of RESTful API services in mind.

> To read more about how a RESTful API server typically handles requests, [see this article](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api#restful).


- JSON over XML when it comes to responses.


- Falcon as how framework of choice.

Reasons:

1. Falcon is 100% tested. All lines of code. Also backed and built by Rackspace Hosting.
2. Python is fun and programs can be developed pretty fast with Python
3. Falcon is compiled with Cython. Speed Speed Speed!

- To validate json body from requests, we are most likely using [Colander](https://github.com/Pylons/colander). [Check out Colander](https://github.com/Pylons/colander) if you have not!


## What SnakeBite is not

Because Snakebite is built to be simple-minded, it only understands CRUD and does the usual validations around CRUD operations (before persisting data into the DB).

As such, the API calls allowable on Snakebite are limited (i.e., probably does not support URL methods like ' PUT restaurants/update_name').

Hence, we are likely to build a Node JS server that sits inbetween Snakebite and the client applciation (e.g., iOS app, frontend web app built with AngularJS). Nicholas C. Zakas (of Normalize.css fame) describes this design [here](http://www.nczonline.net/blog/2013/10/07/node-js-and-the-new-web-front-end/).

![node as a middleware](http://www.nczonline.net/blog/wp-content/uploads/2013/10/nodejs2.png)


