# Overview
This document is designed to show the system design, software design, UI design, and process flow of the Total Briecall project.

# System Design
The design is based around the MVC (Model-View-Controller) design pattern, and utilizes several new technologies in order to fulfill the pattern. The Model is comprised of both database data and API data, the View is dynamically rendered server-side and delivered to the client, and the Controllers are where the data is merged, mangled, and transformed.

![Design](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/MVC%20Design.png)

## Model
The model consist of data from two different sources, the API, and MongoDB.  The FoodRecall model wraps the FDA recall data directly. The FoodResult model is a wrapper around the FDA API search data, which flattens and removes some of the structure enforced by the FDA API. This is done so that the model purely contains information that is used by the views and the controllers. It contains both pagination data from the FDA API, and the result sets (recalls), that have been transformed into FoodRecall models.

![Design](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/Models%20Diagram.png)

## Controller
There are two main controllers in the application, the `recalls` controller and the `comments` controller. The `recalls` controller retrieves `FoodRecall` objects from the FDA adapter, while the `comments` controller retrieves and creates `Comments` from the `mongo` adapter. These results are, in some case, manipulated and returned bac for rendering.

## View
The application consist of two main view sets, the sites views and the api view. the sites main views are the `browse` view, and the `recall` view, while the `api` view is JSON data direct from the api.  The `browse` view uses the `recalls` controller to get `FoodResults` data for rendering. The `recall` view combines both the `recalls` controller and the `comments` controller in order to render its data. Adding comments uses the `comments` controller while the `FoodRecall` model is retrieved from the `recalls` controller.

# Process Flow

![Process Flow](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/Process%20Flow.png)