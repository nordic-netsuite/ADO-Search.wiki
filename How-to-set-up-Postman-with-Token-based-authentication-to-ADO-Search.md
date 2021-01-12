# In Netsuite
### 1. Create Saved search
* Create the saved search based on what it is you want to get in the integration
* Write down the Record type ID and the Search ID
### 2. Create Role
* Name: Name of the role
* Access to the records etc that will be used in the integration
### 3. Create “Integration -> Manage integrations”
* Name: Select a name (used below)
* Select Authentication “Token based authentication” (only this)
* When created make notes on the Consumer key ID and the Consumer secret (_**will only be shown once!!!**_)
### 4. Create “User roles -> Access Tokens”
* Application name: The name selected above
* User: Enter your
* Role: Select user role (the one from above - will probably not work with Administrator role)
* Token name: Name this token
* When created make notes on the Access Token and the Token secret (_**will only be shown once!!!**_)
### 5. Get the address for the avnsSearch “Scripting -> Script deployment”
* avnsSearch: Make a note of the External URL
### 6. The system ID can be retrieved from the URL above, but with bog letters and an “_” instead of an “-“, for example 1234567_SB1


# In Postman
### 1. Install Postman (https://www.getpostman.com/)
### 2. Set up the call
Type : POST<br>URL: from the recorded URL in avnsSearch above<br>Parameters<br>
* Nothing needs to be filled in (will be auto filled)
<!-- -->
Authentication
* Select type: OAuth 1.0
* Select Add authorisation data to “Request Headers”
* Enter Consumer Key, Consumer secret, Access Token, Token secret from above notes
<!-- -->
Under Advanced: 
* Signature Method : AMAC-SHA1
* Version 1.0
* Realm: System ID from above
<!-- -->
Headers
* Key Authorization: will be added automatically
* Add Key “Content-Type: application/json
<!-- -->
Body
* Enter body as:<br>
```
{
"recordType": "Record type ID",
"searchId": "Search ID",
"filters": []
}
```
<!-- -->
Run the call by hitting “Send”<br>
Save the call for later re-runs.








