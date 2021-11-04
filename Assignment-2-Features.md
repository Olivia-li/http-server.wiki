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