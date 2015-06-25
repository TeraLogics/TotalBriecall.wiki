# Developing and Designing Wisconsin Style

## Introduction

Our development process is fairly simple, and we believe that it should be. Typically development processes are cumbersome by nature, but our Agile processes help to streamline that process so our developers can produce quality without too many bureaucratic roadblocks. The next sections will describe the design and development process that we executed for this project.

## The Design Phase

### Mockups

Design can be a very complicated task, especially when there is a lot of input, and that input is contradictory, however we strive to make the design process simple, clear cut and easy. Our UI/UX design process is an iterative human-centered process that evolves over time, implementing feedback and rethinking the user experience, all while maintaining simplicity and quality. The first set of iterations produce a series of mockups, cutups, and imagery that represent a first views of what our stakeholders requested. There are many different design concepts that are presented back to the stakeholders, feedback is gathered, and then we iterate again. The feedback collection part of the process never really ends, but when we have enough information we then begin to build an initial prototype.

This process looks slightly different when designing the back end. The mockups are still pictures and drawings, but look more like UML, Process Flow, and Architecture diagrams, instead of pretty pictures, buttons, and widgets. However the core of the process is the same, getting feedback, implementing, and rethinking.

For this project we used [InVision](http://www.invisionapp.com/) to help with user feedback, and collaboration. It served as a forum for collecting, and aggregating stakeholder feedback, while providing versioned iterations of our design.  It allowed us to see the history and evolution of the design so we could make sure that our future designs did not include missed requirements, failed features, or overall bad ideas.

Here is the link to our InVision interactive design board: https://projects.invisionapp.com/share/UF3C22AEK#/screens

_Note: To see the stakeholder feedback turn on the comments in the bottom left._

### Rapid Prototyping

We usually attempt to get to this phase pretty fast because, lets face it, looking at pictures of a design isn't quite as cool as touching it. Rapid prototyping also allows us to dig in a little deeper on the user experience (UX) or the backend problems that may be found with initial designs. This process is where the product began to take shape, the concepts were fleshed out and the nitty gritty of the product begins.  Once we have a stakeholder approved version of a prototype, the design phase is pushed to the side (only slightly) to begin the work of actually making the buttons do actions, the links navigate, and the data flow.

We never really stop prototyping, but we do begin to focus more on making the product work since the design is fairly set. This doesn't mean that the design can't change or that issues, new requirements, and stakeholder feedback don't get implemented. It means that we begin to get more serious and start travelling down the road to completion.

## Development Process

Our development process is done in short cycles and includes both the design, implementation, and test phases of the product. There are a handful of tools we use to help keep this process in order and running smoothly. We keep track of our product backlog, current sprint tasks, and status in [Trello](http://www.trello.com). The entire team uses it to keep track of the status of in-flight tasks, time estimates on those tasks, and which tasks have been completed. This works hand in hand with our version control system, and issue tracker to make sure that tasks are being pushed through the development process.

Our overall development process is fairly simple. Design -> Prototype -> Implement -> Test -> Deploy and repeat. Sometimes the deployment part doesn't happen, due to tests failing, which helps improve our reliability.

### Version Control

We use git for version control, primarily [GitHub](https://github.com/TeraLogics/TotalBriecall/wiki/Tools#github) for this project. We initially set up a repository, made some basic commits, then branched out from our master into a development branch:

![Branches](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/branches.png)

Once our initial repository was set up and the branches were in place we began commit changes to the development branch. Once the development branch was in a good enough state, we merged those changes into the master branch. If we had major features, we created a feature branch based off of the development branch and worked on the feature.  Once the feature was complete it was merged back into the development branch.

![Git](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/Git.png)

## Testing and Quality Control

These branches were hooked into our [Slack](http://slack.com) development channels, so our teams get notifications when commits are made.

![Slack Integration](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/SlackIntegration.png)

Along with general feature development, our developers are also responsible for writing unit tests and running them before committing code. If any unit tests fail they are responsible for resolving the issues, and rerunning the unit tests to ensure quality. The developers also work closely with the test teams to ensure that unit tests cover all test cases. Out test teams also assist in running unit tests, documenting output, running integration tests, and running load tests. Our CI processes are also kicked off when our branches are committed to. This CI process runs the unit tests on environments that look like our production environment. The test team is also responsible for validating builds, CI reports, and hand testing our staging environments.

### Code Reviews

Part of our quality control process is code reviews. We do a couple different kinds of code reviews. If the change was a basic bug fix, another developer can review the code to make sure it follows our style guides, and that it doesn't have logic issues, or security issues. If the change is a larger change, or a feature addition, a small team including a few developers, an architect, and a designer review the code for a variety of issues such as: style, complexity, logic issues, security issues, and general requirement implementation.

![Code Review](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/Code%20Review%20Meeting.jpg)
### Code Climate

Code Climate is a tool that we use during our development process to look at the quality of our code over time. You can see a more detailed view of what it does and how it works in the [Continuous Integration](https://github.com/TeraLogics/TotalBriecall/wiki/Continuous-Integration#code-climate) wiki page. Ultimately we use this tool to help our team identify pitfalls, and quality issues in our code. Our Testing/QC team is responsible for reviewing this content and reporting important issues.

![Code Climate](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/CodeClimate.png)

### Issue tracking

Finally we use GitHub's [issue tracker] (https://github.com/TeraLogics/TotalBriecall/issues) to track issues found while testing. These are either issues that are found via breaking issues in QA, or by product managers reporting production issues with the product, and/or pointing out unfulfilled requirements. These issues are combed, but into the backlog, and prioritized back into the development process.
![GitHub Issues](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/github issues.png)