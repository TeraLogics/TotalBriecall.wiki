# Overview
This document is designed to show the system design, software design, UI design, and process flow of the Total Briecall project.

# System Design
The design is based around the MVC (Model-View-Controller) design pattern, and utilizes several new technologies in order to fulfill the pattern. The Model is comprised of both database data and API data, the View is dynamically rendered server-side and client templates, and the Controllers are where the data is merged, mangled, and transformed.

![Design](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/MVC%20Design.png)

## Technologies
**[MongoDB](https://www.mongodb.org/)**: Backend Storage for user comments and session storage.

**[NodeJS](https://nodejs.org/)**: Container executing server side JavaScript.

**[ExpressJS](http://expressjs.com/)**: Serves the web pages, and executes the business logic of the MVC components.

**[EJS](http://ejs.co/)**: The template rendering engine for the UI.

**[UnderscoreJS](http://underscorejs.org/)**: Provides validation, and object transformation.

## Model
The model consist of data from two different sources, the API, and MongoDB.  The FoodRecall model wraps the FDA recall data directly. The FoodResult model is a wrapper around the FDA API search data, which flattens and removes some of the structure enforced by the FDA API. This is done so that the model purely contains information that is used by the views and the controllers. It contains both pagination data from the FDA API, and the result sets (recalls), that have been transformed into FoodRecall models.

## Controller
There are two main controllers in the application, the FoodRecalls controller and the Comments controller. The FoodRecalls controller retrieves FoodRecalls from the FDA API, while the Comments controller retrieves and creates Comments.

## View
The application consist of two main views, the recalls view, and the details view.  The recalls view uses the FoodRecalls controller to get food recall data for rendering. The details view combines both the FoodRecalls controller and the Comments controller in order to render its data. Adding and viewing existing comments uses the Comments controller while the FoodRecall details are retrieved from the FoodRecalls controller.

# Process Flow

![Process Flow](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/Process%20Flow.png)