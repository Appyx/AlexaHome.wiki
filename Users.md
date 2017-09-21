
### User Management
With the `manager.jar`you can add, remove and list users.
Each user is defined by a combination of server and client certificates.
These certificates are stored inside the executor skill and lambda skill.

When you invoke the add user command two files are generated:
* `lambda.zip` - contains the code to deploy to the AWS lambda fucntion
* `user.email@something.com.zip` - contains `executor.jar` and `skill.jar`

When you invoke the remove user command these files will be deleted and a new lambda.zip will be generated without the user. So this user cannot use the AWS lambda anymore because there is no certificate stored inside the lambda file.

Note that you need to enter the password for the _Certificate Authority_ each time you add a new user. 

### Updating Packages
With the `manager.jar` you can also initate an update. 
This will simply backup the current _Certificate Authority_ clone the new repository and restore the CA again.
So no users will be deleted. 

Note that if you update the configuration only new users will get updated executor/skill files.
If you want to update a current users you have to remove and add them again.