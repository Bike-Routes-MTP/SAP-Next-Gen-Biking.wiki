The **user package** consists of 3 scripts:
* **Create** an user
* **Read** and user
* **Update** an user


### Create an user
Input POST request:

HTTP body with JSON Body:

    {
	    "email": "john.doe@yakes.com",
	    "password": "password",
	    "firstname": "John",
	    "lastname": "Doe",
	    "allowShare": "true",
	    "wheelsize": 28,
	    "weight": 73
    }


### Read an user

HTTP body with JSON Body:

    {
	    "email": "john.doe@yakes.com"
    }


### Update an user

HTTP body with JSON Body:

    {
	    "email": "john.doe@yakes.com",
	    "password": "password",
	    "firstname": "John",
	    "lastname": "Doe",
	    "allowShare": "false",
	    "wheelsize": 28,
	    "weight": 73
    }

