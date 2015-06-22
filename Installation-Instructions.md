# Step by step deployment instructions for [Heroku](http://www.heroku.com):

## Login

1. Open a browser and navigate to [Heroku](https://id.heroku.com/login)

1. Enter your 'Email address' and 'Password'  
_Note: If you do not have a Heroku account, then select the Sign up option at the bottom and fill in the required fields_

1. Click the 'Log In' button

## Create your application

1. Click on 'Personal Apps' in the left hand menu

1. Click the '+' button on the top right of the page

1. Name your app, and select a region, then click 'Create App'

1. Click Resources

1. Select the '+ Find more add-ons' button, and type 'mongo' in the search box

1. Select the 'MongoLab' add-on from the list (Free add-on)

1. Click Save  

_Note: Be sure to go to the edit the [configuration](https://github.com/TeraLogics/TotalBriecall/wiki/Configuration)_

_Note: You will need an active credit card associated with the account to save add-ons to the application. To do this, select the drop down in the top left and select "Manage Account." Select "Billing" and choose to add a credit card.  Once you've added a credit card, proceed with steps 1-7 above_

![Create App](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/heroku-create.gif)

_Note: Feel free to add any additional add-ons. We will cover this in more depth in the [Configuration Management Wiki](https://github.com/TeraLogics/TotalBriecall/wiki/Configuration-Management) and the [Continuous Monitoring Wiki](https://github.com/TeraLogics/TotalBriecall/wiki/Configuration-Management)_

## Attach your app to [GitHub](https://github.com/TeraLogics/TotalBriecall/)

1. Click on 'Personal Apps' in the left hand menu

1. Click on your application (ex 'total-briecall-example')

1. Click the 'Deploy' menu link at the top

1. Select 'GitHub - Connect to GitHub' from the options

1. Click on the 'Connect to GitHub' button

1. Select the organization 'TeraLogics'

1. Type 'TotalBriecall' in the textbox and click 'Search'

1. 'TeraLogics/TotalBriecall' should show up

1. Click the 'Connect' button

1. Scroll to the bottom of the page to the 'Manual deploy' section

1. Ensure that the 'master' branch is selected, then click the 'Deploy Branch' button

![Enabling GitHub and Deploying](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/heroku-github.gif)

## Enabling CI ([Continuous Integration](https://travis-ci.org/TeraLogics/TotalBriecall))

1. Click on 'Personal Apps' in the left hand menu

1. Click on your application (ex 'total-briecall-example')

1. Click the 'Deploy' menu link at the top

1. Scroll down to the 'Automatic deploys' section

1. Select the 'master' branch

1. Select the 'Wait for CI to pass before deploy' check box, then click the 'Enable Automatic Deploys' button

![Enabling Continuous Integration](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/heroku-ci.gif)