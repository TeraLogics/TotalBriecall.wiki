# Configuration Management, Heroku, and You

Because Total Briecall uses a PaaS solution (Heroku), Configuration Management tasks are greatly reduced.

Other than what application is on the machine, the actual configuration of the OS instance does not matter as it is completely managed by the PaaS solution.  Because of this the only configuration we are responsible for is the configuration and management of our actual application code, and application dependencies.

When using a NodeJS solution, the dependencies are managed via a combination of [NPM](https://www.npmjs.com/) (Node Package Manager), and the package.json included with the application.  The package.json file defines what dependencies are required by the application, as well as what version(s) of those dependencies are allowed.

they provide Configuration management on a per application instance.