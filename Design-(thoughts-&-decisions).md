## API Design
REST principles were followed to build the endpoint. REST API design has a certain level of subjectivity to it, in addition to the defined objectivity.
The API designed was a **POST** method for a single endpoint `/messages`.
The POST body takes an object with a **message** property that takes a string value.
#### Response behavior
* If there is no *message* property or empty string, `400 Bad Request` is returned.
* If the *message* has no parseable content, `204 No Content` is returned.
* Otherwise, based on presence of _mentions, emoticons_ and _links_, the relevant blobs are returned.

## Route Design

## Library usage
### lodash
It is a library that is powerfully optimized to be in situations better than native code.