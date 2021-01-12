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
|`oauth_signature`|A signature generated as described in Section 3.4 of RFC 5849, which describes the OAuth 1.0 specification: https://tools.ietf.org/html/rfc5849.| To create the signature, you need all of the other values listed in this table, among others, such as the HTTP method being used to make the call.<br>With many languages, an OAuth library is available to help you create the signature|


Example of OAuth 1.0 header:<br>
```
Authorization:
OAuth realm="12345", 
oauth_consumer_key="4a3ff6c251a55057bb1e62d8dc8998a0366e88f3a8fe735265fc425368b0f154",
oauth_token="52cfe88fecf2e2b74e833e7dfc4cae79ff44c3ca9f696d61e2a7eac6c8357c3c",
oauth_nonce="qUwlmPvtGCS4sHJe8F7x",
oauth_timestamp="1462453273",
oauth_signature_method="HMAC-SHA1", oauth_version="1.0",
oauth_signature="8PI9lIYxUmUONjxEFJUSMD9oOmc%3D"
```


# The Body
**Example 1: The tiniest form of Body with no extra filters might look like this.**
```
{
	"recordType": "transaction",
	"searchId": "customsearch_my_first_search",
	"filters": []
}
```
Following parameters are available:
|Field |Description |
|-------- |---------- |
|`searchId`|id of saved search in Netsuite. The search must be Public|
|`pageNo`|Page Number starting with 0. Used in conjuction with pageSize|
|`pageSize`| pagseSize=-1:Unlimited, The function will try to return all data.<br>Should only be used if the caller knows the total number of records will not be large.<br> pageSize>0:Number of records per page|
|`filters`|null,[] or [field , operator, value1,value2,..],\"AND\"/\"OR\",[..]]|
|`returnFormat`|json/array<br>**returnFormat=json:** each record will be returned as a json structure with each property name, named after the column Label.<br>**returnFormat=array:** each record will be returned as a json structure with an array of column objects containg information about each column|
|`include`|type\|fieldid. Only used if returnedFormat=json.<br> **type:** The field type of the returned field.<br>**fieldid:** script id of field |
|`returnDateTime`|Iso: All dates are returned in iso format. If omitted the format is the format specified for current user in preferences.|

