## API Design
REST principles were followed to build the endpoint. REST API design has a certain level of subjectivity to it, in addition to the defined objectivity.
The API designed was a **POST** method for a single endpoint `/messages`.
The POST body takes an object with a **message** property that takes a string value.
#### Response behavior
* If there is no *message* property or empty string, `400 Bad Request` is returned.
* If the *message* has no parseable content, `204 No Content` is returned.
* Otherwise, based on presence of _mentions, emoticons_ and _links_, the relevant blobs are returned.

## Route Design
There were couple of design choices in handling the request, parsing content and serving the response.
I picked a middleware based **Option 1** as described below.

### Option 1
The POST request will be sent through a series of middlewares. Each middleware will parse specific content that it is responsible for and augment the `req` object with the data. 

1. checkSplit middleware - checks for presence of message content. Sends `400` on no content. Else, splits message into token array and calls `next`.
2. parseMentions middleware - parses out the _mentions_, augments `req` object and calls `next`.
3. parseEmoticons middleware - parses out the _emoticons_, augments `req` object and calls `next`.
4. parseLinks middleware - parses out the _links_, augments `req` object and calls `next`.
5. final handler - builds `resultObj` object by putting all the parsed objects together from middleware steps 2-4. If empty object, returns `204` denoting no parseable content. Else, returns the parsed JSON response.

### Option 2
A simple controller function that goes through the following linear steps.

1. Tokenizes the content
2. Parses each token 
3. Pushes token into respective arrays of mentions, emotions or links
4. The title of each link in asynchronously (promise-based) resolved
5. Once all link titles are obtained, the response is served based on content of the arrays from step 3.

## Library usage

### [lodash](https://lodash.com/docs)
This one is a no-brainer.
It is a powerful utility library that is optimized to be sometimes multifold better than native implementations.
**DRY** principle.

### [node-metainspector](https://github.com/gabceb/node-metainspector)
I used this library instead of rolling my own since it already had [cheerio](https://github.com/cheeriojs/cheerio) and [request](https://github.com/request/request) under the hood. They are the prime libraries to use for rolling my own anyway. It also has scraped data in convenience object properties. **DRY**!
