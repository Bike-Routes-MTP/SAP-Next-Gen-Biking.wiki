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

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/routes/queryRoutes.xsjs

**HTTP method:** POST

**Body content:**

    {
       "routeIds":[
          {
             "id":100
          },
         {
             "id":101
          }
       ]
    }

**Returns:**

Successful: HTTP Status _200 OK_ with body

    {
       "records":[
          {
             "id":100,
             "latitude":"49.29484758065016",
             "longitude":"8.40395436622985",
             "timestamp":"2017-04-14T10:37:38.968Z"
          },
          {
             "id":100,
             "latitude":"49.29484758065016",
             "longitude":"8.40395436622985",
             "timestamp":"2017-04-14T10:37:38.978Z"
          },
          {
             "id":101,
             "latitude":"37.785834",
             "longitude":"-122.406417",
             "timestamp":"2017-04-25T14:07:11.194Z"
          },
          {
             "id":101,
             "latitude":"37.785834",
             "longitude":"-122.406417",
             "timestamp":"2017-04-25T14:07:13.493Z"
          },
          {
             "id":101,
             "latitude":"37.785834",
             "longitude":"-122.406417",
             "timestamp":"2017-04-25T14:07:14.203Z"
          }
       ]
    }

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* Miscellaneous: HTTP Status _400 Bad Request_ with body `{"code":xxx,"message":"xxxx"}`
