# Saving [Chedda](http://www.urbandictionary.com/define.php?term=chedda&defid=131084) with Platform as a Service

## Introduction

Wikipedia defines [Platform as a Service](https://en.wikipedia.org/wiki/Platform_as_a_service) as "a category of cloud computing services that provides a platform allowing customers to develop, run and manage Web applications without the complexity of building and maintaining the infrastructure typically associated with developing and launching an app. PaaS can be delivered in two ways: as a public cloud service from a provider, where the consumer controls software deployment and configuration settings, and the provider provides the networks, servers, storage and other services to host the consumer's application; or as software installed in private data centers or public infrastructure as a service and managed by internal IT departments."

## Which aaS?

The initial discussion was PaaS or IaaS. This is by far not an easy solution. There are pros and cons to both type of solutions. IaaS gives us more fine grained controls and gives us flexibility that PaaS doesn't, but on the other hand PaaS was an out of the box solution. The decision came down to the answer of several questions:

* Did we need the granularity and control or was it OK to give it up?
* Where should our focus be?
* What was the ultimate goal of the solution?

The answer was ultimately fairly simple... We didn't have the time to set up a complicated mess of products, and we wanted to spend our time writing code rather than configuration. So in came PaaS... The next question we had to answer was what PaaS solution would work best for us? We wanted integration, had requirements to fulfill, and limited time. We knew we were going to write the application with Node.js because we wanted max performance and scalability, so what solutions supported that out of the box? Enter [Heroku](https://www.heroku.com/)!

## Here Comes Heroku

[Heroku](https://www.heroku.com/) is the definition of PaaS, and one of the leading providers of PaaS especially when it comes to developing and deploying applications written with Node.js. This is one of the reasons why we chose this solution over other PaaS and IaaS providers. We could have gone with Amazon Web Services (AWS), but it was almost too much for what we needed, and Amazon is fairly expensive.  We could also have gone with Google App Engine, but it had the same issues.  We wanted something simple enough, that had easy integration with [GitHub](https://github.com/TeraLogics/TotalBriecall/wiki/Tools#github), MongoDB and Travis CI. When it comes to AWS and Google those kinds of configurations are not as simple and straight forward to set up, but with Heroku they were as easy as clicking a button.

Setup was easy with [Heroku](https://www.heroku.com/). Sign in, create an app, add services, attach it to [GitHub](https://github.com/TeraLogics/TotalBriecall/wiki/Tools#github) and deploy. **BAM! DONE!** That easy... They also made it really easy to scale out our application. With a single command we could spin up as many instances as our hearts desired. [Heroku](https://www.heroku.com/) also make it easy to set up a deployment pipeline, so that we can push code down stream to production as its validated and tested. Overall our experience with [Heroku](https://www.heroku.com/) has been great.

