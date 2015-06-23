# Overview

This document is intended to show how the backend design of the Total Briecall project has evolved during development and testing.

# Phase 1: Concept

During the pre-planning meeting, we wanted to decide on what type of product we wanted to build based on the data that was available.
We decided that we wanted to enable less-savvy users easier access to food recalls that affect them in a less time intensive manner.

After some initial data mining and analysis of the provided openFDA dataset, we determined that we would use a simple Node web server
to serve pages, consisting of ejs templates, and it would use an accompanying api. The api would fetch data from the openFDA's api
using more user-friendly inputs and transform it to have more user-friendly outputs. We realized that the dataset was inconsistent
in it's structure in that each text field had no prescribed format. We also realized that some data was wrong or duplicated. All of
this would mean that we needed to work on strategies to normalize the data for the user to both request and view.

The website was also desired to have geolocation-aware features to assist users in determining geographically close recalls, so all
calls would need to be aware of the user's location. Basic user preference saving would allow for additional user-friendly features,
so a backend store would be needed.

The original thought was to use PostgreSQL for various reasons, but since it was harder to integrate with Node's passport module
compared to Mongo and most of the features Postgres provides are unnecessary for this scale project, we chose to use Mongo as the store.

There was some initial discussion about crawling and caching the openFDA's dataset to allow for more powerful querying, but given our
desired features and the limited scale of the project, it would not be necessary to do any caching locally. This did limit us on either
specific features we wanted to provide or potentially the speed at which we could provide them, but it was determined that we had enough
to implement the core of what we wanted, and others could be done with simple workarounds. The only caveat was a potential api query
limit imposed by openFDA. We requested a designated api key to help alleviate this issue.

# Phase 2: Sprint 1 Planning

After getting more of the design for the rest of the site planned, the overall structure of the backend was unchanged. Basic routes
and data structures were discussed and planned for implementation based on UI requirements.

# Phase 3: Sprint 1 Development

During development, more inconsistencies and issues were discovered with the dataset. Specifically, a key issue was found and raised:

**Querying openFDA's api for a specific recall id came back as no results found.**

This meant that several planned features that targeted a specific recall may not be feasible. A request was sent to openFDA for a
potential workaround or bug fix. In the event that no response or fix was to be had, discussions lead back to the possibility of caching
the entire dataset so that we could query the data we needed. This decision was delayed until the next sprint in the hopes a response
would be forthcoming.

# Phase 4: Sprint 1 Integration

Integration with the UI required some inputs to the api to be changed to allow for more dynamic control over data being retrieved. The
results were also formatted (originally just returning the recall data directly from openFDA) to remove unnecessary data and to add
data that provides easier access on the client side to data (i.e. affected states for a recall called out specifically instead of in
the distribution field). More routes were also added to allow for more generalized user information that was still deemed helpful.
