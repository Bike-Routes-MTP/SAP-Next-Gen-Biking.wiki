The **user package** consists of 3 scripts:
* **Create** an user
* **Read** an user
* **Update** an user
* **Verify** an user


### Create an user

**Description:** Is called every time a new user register for the app. Thus, email and password are required, other attributes are optional. The password was already hashed in the app and is only stored in the database. When the user creates his profile, the _updateUser_ script is called.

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
* Internal Server Error: HTTP Status 500 Internal Server Error with body `{"code":500,"message":"Internal Server Error."}`

### Read an user

**Description:** Reads a specific user with the help of the email address. The address is set as a parameter in the url.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/user/readUser.xsjs?email=john.doe@sap.com

**HTTP method:** GET

**Returns:**

Successful: HTTP Status _200 OK_ with body

    {
       "entity":[
          {
             "email":"john.doe@sap.com",
             "firstname":"John",
             "lastname":"Doe",
             "allowShare":1,
             "weight":73,
             "wheelSize":28,
             "burgersBurned": 2.3,
             "wheelRotation": 300,
             "distanceMade": 33.8,
             "co2Saved": 5
          }
       ]
    }

Errors:

* Wrong URL parameters: HTTP Status _400 Bad Request_ with body `{"code": 400, "message": "Invalid url parameter."}`
* User not found: HTTP Status _404 Not Found_ with body `{"code":404,"message":"User john.doe@sap.com not found."}`

### Update an user

**Description:** Updates a specific user. If the password hasn't changed, the value for password is empty.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/user/updateUser.xsjs

**HTTP method:** PUT

**Body content:**

    {
	    "email": "john.doe@sap.com",
	    "password": "password",
	    "firstname": "John",
	    "lastname": "Doe",
	    "allowShare": "false",
	    "wheelsize": 28,
	    "weight": 73,
            "burgersburned": 2.3,
            "wheelrotation": 300,
            "distancemade": 33.8,
            "co2saved": 5
    }

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User john.doe@sap.com successfully updated."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User not found: HTTP Status _404 Not Found_ with body `{"code":404,"message":"User john.doe@sap.com not found."}`
* Internal Server Error: HTTP Status 500 Internal Server Error with body `{"code":500,"message":"Internal Server Error."}`

### Verify an user

**Description:** Verifies if the incoming email and password matches an existing user.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/user/verifyUser.xsjs

**HTTP method:** POST

**Body content:**
    
    {
	    "email": "john.doe@sap.com",
	    "password": "password"
    }

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User verified."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User not found: HTTP Status _404 Not Found_ with body `{"code":404,"message":"User not found."}`
* Internal Server Error: HTTP Status 500 Internal Server Error with body `{"code":500,"message":"Internal Server Error."}`