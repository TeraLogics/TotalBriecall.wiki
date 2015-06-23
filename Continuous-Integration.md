# Test Cases

# Test Tools

The NodeJS community has several tools for unit testing, performance testing, and integration testing.

## Unit/Integration Tests

We chose [Mocha](http://mochajs.org/) for our unit and integration testing. Mocha is open source, regularly updated, and designed to work well for asynchronous testing which is great for JavaScript applications.

## Continuous Integration

[Travis CI](https://travis-ci.org/) is an externally hosted CI system that integrates very well with open and private [GitHub](https://github.com) projects. It also integrates well with our code coverage utilities and with [Heroku](http://heroku.com). We chose [Travis CI](https://travis-ci.org/)for its integration points, easy to use interface and reporting mechanisms.

**_Since this is a public repository, the results are also public and available at: https://travis-ci.org/TeraLogics/TotalBriecall_**

### Set Up

Setting up [Travis CI](https://travis-ci.org/) was really easy. All we needed to do was to sign in with our [GitHub](https://github.com) account, Sync our repositories, and turn on integration for our repository. We also added a `.travis.yml` file to our code repository and added a few instructions to it to tell [Travis CI](https://travis-ci.org/) what to do.

### Configuration
Our custom `.travis.yml` file is configured to tell [Travis CI](https://travis-ci.org/):

* What version(s) of NodeJS we wanted to test against
* What our additional testing dependencies are
* Our [Heroku](http://heroku.com) configuration
* [Slack](https://slack.com/) configuration

We provided our [Heroku](http://heroku.com) information so that once our build passed, test results could be passed on so an automated deployment decision could be made by [Heroku](http://heroku.com)  based on the passing score or our tests. As long as all of our unit tests pass, [Heroku](http://heroku.com) will go ahead and deploy our code to the live running instances.

We also decided to integrate [Slack](https://slack.com/), which our team uses for communication, so that the team gets notified when a build passes or fails.

Lastly, our build process also includes generation of a code coverage report, and submission of that report to [Coveralls](https://coveralls.io/). See below for more details.

### Results

[Travis CI](https://travis-ci.org/) keeps track of our build history and provides views into the build process and the test results so we know exactly what tests, or build processes failed so we can take corrective action. It also generates a badge image that shows whether or not the build is passing or errored. This is tagged directly at the top of the [README.md](https://github.com/TeraLogics/TotalBriecall/blob/master/README.md)

![Badges](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/README-badges.png)

## Code Coverage

[IstanbulJS](https://gotwarlost.github.io/istanbul/) is an open-source code coverage utility that works hand-in-hand with [Mocha](http://mochajs.org/) to generate code coverage based on unit tests.

[Coveralls](https://coveralls.io/), much like [Travis CI](https://travis-ci.org/), is an externally hosted code coverage tool that also integrates very well with open and private [GitHub](https://github.com) projects. 