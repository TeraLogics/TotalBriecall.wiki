# Configuration Management, Heroku, and You

Because Total Briecall uses a PaaS solution (Heroku), Configuration Management tasks are greatly reduced.

Other than what application is on the machine, the actual configuration of the OS instance does not matter as it is completely managed by the PaaS solution.  Because of this the only configuration we are responsible for is the configuration and management of our actual application code, and application dependencies.

When using a NodeJS solution, the dependencies are managed via a combination of [NPM](https://www.npmjs.com/) (Node Package Manager), and the package.json included with the application.  The package.json file defines what dependencies are required by the application, as well as what version(s) of those dependencies are allowed.

As for actual application configuration values, such as connection strings, they are managed by Heroku.  When an NodeJS application is deployed, its settings are configured in the Configuration Variables section of the app. Once those settings are set, they apply to any instances (Dynos) that are running the application.  Since configuration Management is bound at the application level it becomes very easy to maintain as all Dynos running that application because they will all automatically receive the same configuration.

Configuration variables can either be set via the interface or via the Heroku Toolbelt CLI command:

#### UI

![UI](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/heroku-config.gif)

#### Heroku Toolbelt CLI

`heroku config:set MY_KEY1=MYVALUE_A MY_KEY2=MYVALUE_B`