## Amazon

At first you need to setup some Amazon services.
If you already know a developer who is ready to share his AWS Account you can skip the Admin part.

### User
* Register an [Amazon Developer Account](https://developer.amazon.com)
* Open a tab in your browser and go to _Apps & Services/Login with Amazon_
* Click _Create new security profile_
* Enter something into the fields
* Click the button _Show Client ID and Client Secret_ and keep the tab open in your browser
* Open a new tab and go to _Alexa/Alexa Skills Kit_ and create a new Skill
* Choose _Smart Home Skill_
* Choose a payload version (only v2 is supported at the moment)
* At the configuration page enter the arn (_arn:aws:lambda..._) of your admin (If you are admin continue with the Admin section)
* For Authorization Url enter: _https://www.amazon.com/ap/oa/?redirect_url=_
* Enter the client id from the other tab in your browser
* For Scope enter :_profile_
* Copy a redirect url and add append it onto the other url in the Authorization URL
* Select _Auth Code Grant_
* Enter _https://api.amazon.com/auth/o2/token_ for Access Token URI
* Enter your client secret from the other tab in your browser
* Copy the Url you just appended onto the Authorization URL
* Go to the other tab in your browser and click on your security profile
* Go to Web Settings and paste the url into the _Allowed Return URLs_ field
* Go back to the other tab and copy the application id at the top.
* Send it to your admin.
* Done.

### Admin
* register an [AWS Account](https://aws.amazon.com)
* login to your account and enter _lambda_ into the search box.
* click _create function_
* select the _alexa-smart-home-skill-adapter_ blueprint
* enter the application id of the Skill from the Developer Portal and set the checkbox _Enable trigger_ 
* change the runtime to _Node.js 6_
* enter _index.handler_ into the handler box
* click _create role from templates_
* choose the _Simple Microservice permissions_
* create the function
* Done

Keep in mind every time you share your account with another person you need to add the application id as trigger to your lambda function.

Now the ugly part is over. Lets start with the fun part.


##Manager
Download

## Skill




## Executors


## Plugins