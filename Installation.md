## Introduction

This guide is pretty long but all these steps are necessary.
Without AlexaHome you would end up with reading the documentation and figuring out how to develop a skill.
You would need to think about encryption and authentication.

Note that all this steps are also required if you don't use AlexaHome. You only have to do all these steps once. The plugin configuration is really straight forward compared to this guide. 
Without AlexaHome you would do these steps over and over again for each device.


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
* For Scope enter: _profile_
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


## Prerequisites
Install the following tools on your system:
* git
* gradle
* openssl
* java

## Manager
* Download the manager.jar from the releases section of this repository
* Start it with `java -jar`
* Enter _install_
* Start it again with `java -jar`
* Enter _add user_
* During the assistant enter the local ip and port where your skill.jar will be placed in the future (You cannot change this afterwards).
* During the assistant also enter the remote domain and the port where your router can be reached (The router which routes requests to your skill).
* Take the `lambda.zip` and upload it to your lambda function. (There is a _Upload Zip_ button in the portal)
* Don't delete the created _AlexaHome_ folder or you will not be able to add another user later.
* Take the zip-file with your email address and put it somewhere (it contains the skill and the executor)
* (Note: If you are using a global build directory for gradle, the installer will fail and you don't get a zip with your email address. In this case you have to grab the executor and the skill manually from your directory)

## Skill

* Place your skill at the location you entered during the _add user_ configuration
* Start it with `java -jar`
* If you are behind a router you need to configure port forwarding on the router.

## Executors
* Place the executor at any location you want. You can copy the jar as often as you want and have multiple executors.
* Start the executor(s) with `java -jar`
* If your executor(s) and skill are behind the same router start the executor with the `--local` option
* Now a new folder called _plugins_ is created for each executor you started
* Place your plugins in there. You can add the [test plugin](https://github.com/Appyx/AlexaHomePlugins/releases) to test your configuration.
* Open your Alexa App add the skill and link it with your account.
* Ask her to turn on one of the loaded plugins (You see the names in the log output of the executor).

Now you can start to develop your own plugins.