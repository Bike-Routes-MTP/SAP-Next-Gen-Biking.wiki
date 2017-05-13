The **report package** consists of 2 scripts:
* **Create** an user
* **Query** and user



### Create a report

URL: https://h10-d03.ucc.ovgu.de/gbi-student-030/report/createReport.xsjs
HTTP method: _POST_

    {
	    "email": "john.doe@yakes.com",
	    "password": "password",
	    "firstname": "Bartosz",
	    "lastname": "Wilkusz",
	    "allowShare": "true",
	    "wheelsize": 28,
	    "weight": 73
    }

HTTP body with JSON Body:


### Query a report

URL: https://h10-d03.ucc.ovgu.de/gbi-student-030/report/queryReport.xsjs
HTTP method: _GET_

**Returns:**

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User john.doe@sap.com successfully created on Hana."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User exists: HTTP Status _400 Bad Request_ with body `{"code":409,"message":"User john.doe@sap.com already exists."}`


