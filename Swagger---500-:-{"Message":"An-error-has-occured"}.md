### Issue
The API test environment cannot load and the APIs cannot be tested

### Exception
![exception](https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12.1/Obstacles%20for%20Developers/swagger%20doc%20is%20not%20loading/swagger.PNG?raw=true)

### Solution

System.Net.Http.Formatting must be added to the web.config

![solution](https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12.1/Obstacles%20for%20Developers/swagger%20doc%20is%20not%20loading/sol1.PNG?raw=true)


### Additionally
Check also if the user table has a token column and is available in the workspace in the user mapping file of the token.

