Welcome to the ADO-Search wiki!


# Summary<br>
ADO Search is a method to be used by external systems to get information from Netsuite by calling a REST-function. Head components in the system are Saved Searches and a script that describes the implementation of the REST-function. A Saved Search defines what record type to get from the system and may also contain one or more filters to reduce the number of results. The Saved Search also describes what fields to be read on the record<br><br>
The REST-call can contain additional filters to further reduce the number of results.

# The REST function
The REST function is a flexible API used to communicate with Netsuite. Functions can be tailored to fit the customer needs. The Http call consists of two parts, header and body. The format for the body is based on JSON, this must be defined in the header by setting “Content-Type” to “application/json”.<br><br>
In order to test a REST function one can use an application called Fiddler. Fiddler is a Windows application, but can be run in OS X using Wine. If that’s not an option one can install an application called Postman.

# Authentication
## Non tokenbased authentication
Calling the REST function is done by a http POST call were the authentication is done inside the http-header.<br>
The correct web address for ADO Search that should be called, can be found in Netsuite by going to Customization/Scripting/Script Deployment and look for ADO Search. Open the deployment and look for EXTERNAL URL.<br><br>
Header information that must be present is: <br>
Host: rest.netsuite.com<br>
Authorization: NLAuth nlauth_account=aaa, nlauth_email= zzz,nlauth_signature= xxx, nlauth_role=yyy<br>
Content-Type: application/json; charset=UTF-8<br>
Content-Length: nnn<br><br>
Be careful when writing Authorization, it must be written exactly as above (except for values like aaa, zzz, yyy and xxx which should be replaced by correct values, see Error! Reference source not found.).  Content-Length is the number of characters in body.<br>

## Token based authentication
An OAuth 1.0 RESTlet authorization header requires the data described in the following table. Some of these values can be obtained from the NetSuite UI. Other values must be calculated. Typically, your integration should include logic to identify these values and generate the finished header. Follow the OAuth 1.0 protocol to create the authorization header.<br><br>
The correct web address for ADO Search that should be called, can be found in Netsuite by going to Customization/Scripting/Script Deployment and look for ADO Search. Open the deployment and look for EXTERNAL URL.

|Field |Description |	Notes |
|------- | -------- | -------|
|`realm` | The ID of the NetSuite account where the RESTlet is deployed. | You can find this value at Setup > Company > Classifications > Subsidiaries > New (Administrator), in the Account ID field. |
|`oauth_consumer_key`|The consumer key for the integration record being used to track the calling application. This string was created when you checked the Token-based Authentication box on the integration record and saved it. To create an OAuth header, you also need the consumer secret that goes with the key, although you do not use the secret explicitly. If you no longer have these values, you can regenerate them in Netsuite..| |
|`oauth_token`|A token that represents a unique combination of a user and an integration record| |
|`oauth_nonce`|A unique, randomly generated alphanumeric string of 6-64 characters.| |
|`oauth_timestamp`|A current timestamp in Unix format.| |
|`oauth_signature_method`|A hash algorithm that can be used to create an RFC 2104-compliant signature.|Supported choices are:<br>1. HMAC-SHA1<br> 2. HMAC-SHA256 |
|`oauth_version`|The version of OAuth being used.|Only one value is supported: 1.0|
|`oauth_signature`|A signature generated as described in Section 3.4 of RFC 5849, which describes the OAuth 1.0 specification: https://tools.ietf.org/html/rfc5849.| To create the signature, you need all of the other values listed in this table, among others, such as the HTTP method being used to make the call.<br>With many languages, an OAuth library is available to help you create the signature



