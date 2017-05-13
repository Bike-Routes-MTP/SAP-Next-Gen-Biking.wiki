The **user package** consists of 3 scripts:
* **Create** an user
* **Read** and user
* **Update** an user


### Create an user

**Description:** Email and password are required, other attributes are optional. The password was already hashed in the app and is only stored in the database.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/user/createUser.xsjs

**HTTP method:** Post

**Body content:**

    {
	    "email": "john.doe@sap.com",
	    "password": "password",
	    "firstname": "John",
	    "lastname": "Doe",
	    "allowShare": "true",
	    "wheelsize": 28,
	    "weight": 73
    }

**Returns:**

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User john.doe@sap.com successfully created on Hana."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User exists: HTTP Status _400 Bad Request_ with body `{"code":409,"message":"User john.doe@sap.com already exists."}`

### Read an user

**Description:** Parameters

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/user/readUser.xsjs?email=john.doe@sap.com

**HTTP method:** GET

**Returns:**

Successful: HTTP Status _200 OK_ with body

    {
	    "email": "john.doe@sap.com",
	    "password": "password",
	    "firstname": "John",
	    "lastname": "Doe",
	    "allowShare": "true",
	    "wheelsize": 28,
	    "weight": 73
    }

Errors:

* Wrong URL parameters: HTTP Status _400 Bad Request_ with body `{"code": 400, "message": "Invalid url parameter."}`
* User not found: HTTP Status _404 Not Found_ with body `{"code":404,"message":"User john.doe@sap.com not found."}`

### Update an user

**Description:**

**HTTP method:** PUT

**Body content:**

    {
	    "email": "john.doe@sap.com",
	    "password": "password",
	    "firstname": "John",
	    "lastname": "Doe",
	    "allowShare": "false",
	    "wheelsize": 28,
	    "weight": 73
    }

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User john.doe@sap.com successfully updated."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User not found: HTTP Status _404 Not Found_ with body `{"code":404,"message":"User john.doe@sap.com not found."}`
