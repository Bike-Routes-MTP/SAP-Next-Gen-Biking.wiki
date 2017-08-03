The **user package** consists of 3 scripts:
* **Create** an user
* **Read** an user
* **Update** an user
* **Verify** an user


### Create an user

**Description:** Is called every time a new user register for the app.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/createUser.xsjs

**HTTP method:** Post

**Body content:**

    {
	    "email": "john.doe@sap.com",
	    "password": "password",
	    "firstname": "John",
	    "lastname": "Doe",
	    "allowShare": "true",
	    "wheelsize": 28,
	    "weight": 73,
        "burgersburned": 2.3,
        "wheelrotation": 300,
        "distancemade": 33.8,
        "co2saved": 5
    }

**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* User exists: HTTP Status _409 Conflict_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Read an user

**Description:** Reads a specific user with the help of the email address. The address is set as a parameter in the url.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/readUser.xsjs?email=john.doe@sap.com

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
             "wheelsize":28,
             "burgersburned": 2.3,
             "wheelrotation": 300,
             "distancemade": 33.8,
             "co2saved": 5
          }
       ]
    }

Errors:

* Wrong URL parameters: HTTP Status _400 Bad Request_
* User not found: HTTP Status _404 Not Found_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Update an user

**Description:** Updates a specific user.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/updateUser.xsjs

**HTTP method:** POST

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

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Verify an user

**Description:** Verifies if the incoming email and password matches an existing user.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/verifyUser.xsjs

**HTTP method:** POST

**Body content:**
    
    {
	    "email": "john.doe@sap.com",
	    "password": "password"
    }

Successful: HTTP Status _200 OK_

Errors:

* Invalid JSON: HTTP Status _400 Bad Request_
* User not found: HTTP Status _404 Not Found_
* Internal Server Error: HTTP Status _500 Internal Server Error_