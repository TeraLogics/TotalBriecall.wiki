### **Introduction**
This is the documentation for the settings in the Total Briecall **config.json** file. There are several conventions in use herein:
* (**default** = `value`)    
  Indicates the default value for a setting.
* **DEPRECATED**    
  Indicates that a setting is deprecated and will be removed in the future. For settings marked as deprecated, an entry in the **Deprecation Schedule** will be present to indicate in what version those settings will be removed.
* When a specific set of values are valid, a nested list of valid values will be provided below the setting. `true` and `false` are not explicitly listed for Boolean values.
* When a numerical value is in specific units, the units will be listed at the end of the sentence as, "...in units."

### **Deprecation Schedule**
This table indicates in what version each of these deprecated settings will be removed.

------

# *Configuration Settings*

* `FACEBOOK_APPID` - The app ID for the desired Facebook app.
* `MONGOLAB_URI` - The url to the mongo DB instance.
* `NEW_RELIC_LICENSE_KEY` - The license key for New Relic.
* `NODE_ENV` - The environment. (**default** = ``"production"``)
* `PORT` - The port to listen on. (**default** = `5000`)
* `SECRET` - The secret to use for encryption. (**default** = `foobarbaz`)
* `SESSIONLENGTH` - The session length in milliseconds. (**default** = `3600000`)
* `USPS_USER` - The username for the USPS API.
* `OPENFDA_KEY` - The OpenFDA API key.

# Editing the configuration

1. Click on 'Personal Apps' in the left hand menu

1. Click on your application (ex 'total-briecall-example')

1. Click the 'Settings' menu link at the top

1. Scroll to the 'Config Variables' section

1. Click on the 'Reveal Config Vars' button

1. Click the 'Edit' button

1. Add/modify configuration variables per the configuration

![Config](https://raw.githubusercontent.com/wiki/TeraLogics/TotalBriecall/images/heroku-config.gif)