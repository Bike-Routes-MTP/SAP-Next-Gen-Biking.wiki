The **report package** consists of 3 scripts:
* **Save** routes
* **Query** routes
* **Get** basic routes information


### Save routes

**Description:** Save the gps points and statistics of one or more routes in the database.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/saveRoute.xsjs

**HTTP method:** POST

**Body content:**

    {
        "tracks": [
            {
                "gpsPoints": [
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
                ],
                "distance": 19.5,
                "calories": 400
            }
        ]
    }

**Returns:**

Successful: HTTP Status _200 OK_

    {
        "id": [
            257
        ]
    }

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get routes

**Description:** Query the database for all routes corresponding to the received _route keys_ from the request.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getRoutes.xsjs

**HTTP method:** POST

**Body content:**

    {  
       "routeIds": [  
          100,
          101
       ]
    }

**Returns:**

Successful: HTTP Status _200 OK_

     {
	"100": [{
		"latitude": "49.29484758065016",
		"longitude": "8.40395436622985",
		"timestamp": "2017-04-14T10:37:38.968Z"
	}, {
		"latitude": "49.29484758065016",
		"longitude": "8.40395436622985",
		"timestamp": "2017-04-14T10:37:38.978Z"
	}],
	"101": [{
		"latitude": "37.785834",
		"longitude": "-122.406417",
		"timestamp": "2017-04-25T14:07:11.194Z"
	}, {
		"latitude": "37.785834",
		"longitude": "-122.406417",
		"timestamp": "2017-04-25T14:07:13.493Z"
	}, {
		"latitude": "37.785834",
		"longitude": "-122.406417",
		"timestamp": "2017-04-25T14:07:14.203Z"
	}]
    }

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get basic route information

**Description:** Given keys, this service returns basic route information for every key

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getBasicRoutesInfo.xsjs

**HTTP method:** POST

**Body content:**

    {  
       "routeIds": [  
          100,
          101
       ]
    }

**Returns:**

Successful: HTTP Status _200 OK_

     {
        "routesInfo": [
            {
                "id": 100,
                "startTime": "2017-10-02T13:36:55.513Z",
                "endTime": "2017-10-01T13:36:55.513Z"
            },
            {
                "id": 101,
                "startTime": "2017-10-04T03:40:26.015Z",
                "endTime": "2017-10-03T03:40:26.015Z"
            }
        ]
    }

Errors:
* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_