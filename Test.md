## API Test Coverage
- **mochaJS** was used to run the test.
- **chaiJS** expect assertion style was used.
- **supertest** was used to run API requests.

There is a suite of 20 test cases divided into test plans targeting mentions, links and emoticons.

The test file can be broken down further into multiple files with focus of test.

I've focused purely on API end-point testing, in lieu of it being a new feature.
As the API gets mature, it would be worthwhile to consider unit testing of modules, middlewares etc.
[SinonJS](http://sinonjs.org/) is a powerful library for that purpose.