# Step by step deployment instructions for [Total Briecall](http://www.totalbriecall.com):

1. Navigate to [GitHub](https://github.com/TeraLogics/TotalBriecall).
1. Scroll to the README section and click the 'Deploy to Heroku' button _Note: If you do not have a Heroku account you may need to create one at this point. See [Login / Create Account](https://github.com/TeraLogics/TotalBriecall/wiki/Installation-Instructions#login--create-account) for further instructions_.
1. Fill in the App Name field (_This is optional_).
1. Scroll down to the Config Variable section.
 1. If you have a [New Relic](https://github.com/TeraLogics/TotalBriecall/wiki/Backend-Technologies#new-relic-paid) API key enter it into the `NEWRELIC_KEY` configuration variable. If you do not have one, you can deploy the application and add a key later, however your application will not be continuously monitored and analytics will not be available until this is complete.
 1. Fill in the `USPS_USER` field with your USPS API key. If you do not have a USPS API key, follow the instructions to [create one]().
 1. If you have a Facebook App ID enter it in the `FACEBOOK_APPID` field. If you do not have one, you can deploy the application and add your app id later. Your application will not have direct Facebook sharing integration until this is configured.
 1. If you have an OpenFDA API key enter it into the `OPENFDA_APIKEY` field. If you do not have an OpenFDA API key, you can still deploy the application and add an API key later. This key is not required, but if it is supplied the OpenFDA API will allow more request per minute and total requests per day.
 1. If you have a [StatusPage.io](https://github.com/TeraLogics/TotalBriecall/wiki/Backend-Technologies#statuspageio-paid) status page, go ahead and enter the url in the `STATUS_PAGE_IO_URL` configuration variable. If you do not supply this, there will not be an externally available status page for your application. This integration is not required, but is a nicety for your users.
1. Click the 'Deploy for Free' button.

## Login / Create Account

1. Open a browser and navigate to [Heroku](https://id.heroku.com/login)

1. Enter your 'Email address' and 'Password'  
_Note: If you do not have a Heroku account, then select the Sign up option at the bottom and fill in the required fields_

1. Click the 'Log In' button   
_Note: You will need an active credit card associated with your account to save add-ons to the application. To do this, click your user name from the top of the left menu and select "Manage Account." On the page that loads, select "Billing" and follow the steps to add a credit card.  No charges to your card will result from this process. The card is required simply to proceed._

## Create your application

1. From the daskboard view, click on 'Personal Apps' in the left hand menu

1. Click the '+' button on the top right of the page

1. Name your app, and select a region, then click 'Create App'

1. Click Resources

1. Click the '+ next to the "Find more add-ons" to expand a search option. Type 'mongo' in the search box

1. Select the 'MongoLab' add-on from the list 

1. Click Save  

_Note: Be sure to go to the edit the [configuration](https://github.com/TeraLogics/TotalBriecall/wiki/Configuration)_

![Create App](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/heroku-create.gif)

_Note: Feel free to add any additional add-ons. We will cover this in more depth in the [Configuration Management Wiki](https://github.com/TeraLogics/TotalBriecall/wiki/Configuration-Management) and the [Continuous Monitoring Wiki](https://github.com/TeraLogics/TotalBriecall/wiki/Configuration-Management)_

## Attach your app to [GitHub](https://github.com/TeraLogics/TotalBriecall/)

1. From the daskboard view, click on 'Personal Apps' in the left hand menu

1. Click on your application (ex 'total-briecall-example')

1. Click the 'Deploy' menu link at the top

1. Select 'GitHub - Connect to GitHub' from the options   
_Note: If you do not have a [GitHub](https://github.com) account, select 'Sign up' from the top right hand side of the page that loads. Once complete with the sign up, navigate back to the Heroku 'Deploy' page and select 'Connect to GitHub' option._

1. Click on the 'Connect to GitHub' button

1. Select the organization 'TeraLogics'

1. Type 'TotalBriecall' in the search box and click 'Search'

1. Click the 'TeraLogics/TotalBriecall' option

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

# Facebook App ID

## Login / Create Account

Log into or create an account on Facebook.

## Access Developers' Page

Go to [Facebook's Developers page](https://developers.facebook.com). It will ask you to accept their user agreement. If you agree, continue.

## Setup New Facebook App

In the upper left hand corner, there should be a link for 'My Apps'. Click the button, then select 'Add a New App':
![New App](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/fbdev-new-app.jpg)

From the modal dialog that comes up, select 'Website':
![Website App](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/fbdev-web-app.jpg)

Enter in a name for your app. We needed our main app as well as some development apps, so you can see how we named ours below.
Enter a name, and then hit 'Create New Facebook App ID'.
![App Name](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/fbdev-app-name.jpg)

Wait for Facebook to generate your app. Once it's done, you will get a small options dialog. Unless you have made another app before that
you want to attach this as a test app to, select no for the first option. For category, we went with 'Reference'. Afterwards, click 'Create App ID'.
![New App Dialog](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/fbdev-newapp-dialog.jpg)

It will show you more information about their SDK, which you don't need. At the bottom of the page should be a box for the url you will be using with the app. Our main app uses 'total-briecall.herokuapp.com'. Enter whatever url your app will be using. It is important to match the url correctly. Once entered, hit 'Next'.
![New App Dialog](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/fbdev-app-url.jpg)

Facebook will then show you some more integration information, which you also don't need. At the bottom under 'Next Steps' is a link to the app's [Developer Dashboard](https://developers.facebook.com/apps/).

## Get App ID

Go to your app's [Developer Dashboard](https://developers.facebook.com/apps/). At the top will be a window with 'App ID'. Use that ID in your Heroku configuration under the key 'FACEBOOK_APPID'.
![App Dashboard](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/fbdev-app-dash.jpg)
