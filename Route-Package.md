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

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"Report successfully saved on Hana."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* Miscellaneous: HTTP Status _400 Bad Request_ with body `{"code":xxx,"message":"xxxx"}`


### Query routes

**Description:** Query the database for all routes corresponding to the received _route keys_ from the request.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/importData/queryRoutes.xsjs

**HTTP method:** POST

**Returns:**

Successful: HTTP Status _200 OK_ with body

    {
      "records": [
        {
          "id": 1,
          "type": "Recommendation",
          "description": "Recomm",
          "timestamp": "2017-05-10T07:14:41.055Z",
          "latitude": "21.282111",
          "longitude": "-157.832111"
        },
        {
          "id": 2,
          "type": "Recommendation",
          "description": "No information",
          "timestamp": "2017-05-10T07:16:00.450Z",
          "latitude": "21.28115468272669",
          "longitude": "-157.8358281589912"
        }
      ]
    }

Errors: 

* Miscellaneous: HTTP Status _400 Bad Request_ with body `{"code":xxx,"message":"xxxx"}`


