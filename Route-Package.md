The **report package** consists of 2 scripts:
* **Save** routes
* **Query** routes


### Save routes

**Description:** Save one or more routes in the database.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/importData/bringItToHana.xsjs

**HTTP method:** POST

**Body content:**

    {
    	    "tracks": [
    	    	[
    	   	    	     {
    	    	    	    	    "lat": 49.294847580650163,
    	    	    	    	    "timestamp": 1492173458968,
    	    	    	    	    "long": 8.4039543662298506
    	    	    	    },
    	    	    	    {
    	    	    	    	    "lat": 49.294847580650163,
    	    	    	    	    "timestamp": 1492173458978,
    	    	    	    	    "long": 8.4039543662298506
    	    	    	    }
    	    	    ]
    	    	]
    }

**Returns:**



### Query routes

**Description:** Query the database for all routes corresponding to the received _route keys_ from the request.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/importData/queryRoutes.xsjs

**HTTP method:** POST

**Returns:**




