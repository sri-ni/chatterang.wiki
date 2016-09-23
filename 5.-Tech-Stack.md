## Tech Stack
- nodeJS
- mocha, chai and supertest
- babel
- es6/es7
- apidocJS
- ssl cert & https
- passportJS
- mysql
- sequelize

#### Authentication
The code base has the support for protecting the API using passportJS JWT authentication, if needed. 
Routes like `/books` has sample implementations of it. 

#### Persistence
The persistent layer with mysql and ORM sequelize can be used to build the client/user accounts. These accounts are used in the combination of passportJS and JWT to protect the API endpoints.

The parse JSON response can also be stored in a key-value based distributed nosql DB like [Cassandra](http://cassandra.apache.org/).

#### Deployment
Thoughts on deployment are using either AWS or digital ocean on top of a ubuntu VM, using nginx and the reverse proxy.
`node clusters` npm scripts are in place to do parallel processing across **clusters**.