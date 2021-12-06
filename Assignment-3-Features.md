## Features
We’ve built a basic server that is able to serve information about a file directory to the client when they access localhost:8080 in their browser. Users are able to go through the folder structure and download files within these folders. Thus we’ve built our HTTP server to be able to handle HTML content and files when hit with the proper GET request. We decided on these functions because they make up the majority of the requests on the internet. We decided to create enough functionality that a static website could be built with our server. 

We’ve also built error handling capabilities to handle a small handful of errors such as the following: RequestURITooLongError, ForbiddenRequestError, NotFoundError, BadRequestError and UnsupportedMethodError. We chose this subset of errors to handle the shortfalls of our server. We currently do not support any other type of HTTP request other than GET so the UnsupportedMethodError is extremely helpful. 

Tests were also built out to make sure that we properly handled our errors and that our GET request was behaving properly.  

## Features Missed
Unfortunately, serving files isn’t currently working. We were unable to format the HTTP messages to the browser in a way that preserved the bytes being transferred. A large issue we ran into was the data being altered in transmission. Some theories were this may have had to do with bytes getting encoded as utf-8 strings when being sent over the socket. Due to lack of time, we were unable to get to the bottom of this. 

We also attempted to initially send files to the browser via gzip and then chunking. We ran into a similar issue of the browser not understanding the format of the message we were sending. We believe this is also due to message encoding issues as the format for sending chunked messages is a number in hexadecimal to indicate chunk size, then a carriage return in one message. Then the next message would have the data, followed by a carriage return. This would continue once all chunks are transmitted, and then we would transmit ‘0\r\n’ and then ‘\r\n’ to tell the browser that we are done transmission. Unfortunately the browser would read the first two messages (chunk size, and data) and then return a network error message. Using Edge and Postman gave the same error as Chrome, and there wasn't enough information to debug the issue in time.

Code for both attempts can be found in the repo in the HttpServerController.js file under the createHttpResponseFromFile function.

## Acceptance Criteria
We decided that a functioning static website would be our acceptance criteria. Users would be able to navigate through links and use a GET request to grab the HTML content for the corresponding page. We also had links to download files that were also retrieved via a GET request.  

