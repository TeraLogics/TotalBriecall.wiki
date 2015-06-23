# Continuously Monitoring for Rancid Cheese

Total Briecall uses several different monitoring technologies to make sure our customers don't experience downtime, and that we are notified of issues before they are.

We use [Pingdom](https://www.pingdom.com/), [New Relic](http://newrelic.com/), and [StatusPage.io](https://www.statuspage.io/) to help us report on many different kinds of statistics including:

* Uptime
* Response Time
* Memory Utilization
* Errors
* Avg Throughput
* Transaction Response Time (DB and Web)
* Total Instances (Dynos)
* SLA
* Scalability

These tools integrate with [Heroku](http://www.heroku.com), and with the actual code to report issues to our devops team.

## [New Relic](http://newrelic.com/)
This tool monitors the internals of our application providing in depth analysis of our NodeJS processes.

### Error Reporting

[New Relic](http://newrelic.com/) reports any errors that are produced in the code which help our teams to identify issues as they happen and provide state information so the errors are easily troubleshot, fixed, unit tested, run through the [CI]() system, and ultimately deployed automatically.

### SLAs

Because [New Relic](http://newrelic.com/) is integrated into our code, it can report transaction level statistics. This allows us to implement SLAs for our API and if those SLAs are broken our teams get notified. This is important not only to determine slow transactions, but can also alert our teams to larger system problems with external resources, such as third party APIs, and data stores.