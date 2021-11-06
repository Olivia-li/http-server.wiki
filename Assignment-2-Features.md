## Rationale 
After a talk with Greg (our primary stakeholder) we decided to only implement the GET request. It is the most important to get right since it was the most basic and the most often used. It would also allow us to have bandwidth to get it almost perfect. 


## Features 
We'll only be building functionality for the GET request. 
* Serving a some simple text back to the client if they access localhost:8080 in their browser or if they hit localhost:8080 with an api tester. 
* URL parsing 
  * Be able to separate the URL parameters into a hash
* Request parsing. Be able to parse the request string to grab the following attributes
  * Host (string)
  * Target Request (string)
  * body (hash)
  * headers (hash)
  * HTTP Version (string)

## Member Contributions

Maggie Zhu
* Defined errors and added error checking for httpGet
* Wrote test suite for HttpServerController
* Helped with testing/troubleshooting GET response implementation
* Updated package.json and main README.md
* Took meeting notes and posted them to Notion page
* Added A2 documentation to Notion page

Olivia Li
* Created URL parsing logic to turn URL parameters into a hash
* Created Headers parser to change headers into a hash 
* Created body parser to turn the request body into a hash 
* Created a request parser to grab the Host, target request and method 
* Set up the GitHub Wiki 
* Added hot reloading to the environment so development isn’t so painful and sad 

Kanwarjaspreet Jaura
* Separated logic into Models, Controllers, Services to attempt to conform to MVC
* Created HttpServerService to read incoming connection from a browser, parse it into JS objects for easy access, and send it to the correct method type, and then send the message back to the client on the socket connection
* Modified implementation of the httpGet function to provide the correct structure of headers and body such that a modern browser is able to understand and display the data being sent back via the socket (set content type, content length, and connection headers)
* Created a test suite for the HttpServerService to have confidence in the correctness of the code
* Created bash and Windows CMD scripts to build the docker image, run the application, and open the user’s default browser to connect with our web server
* Set up meetings to figure out next steps, work on post-mortem, codebase, etc
* Contributed to A1 post-mortem, and A2 documents regarding goals and next steps
