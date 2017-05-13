The **report package** consists of 2 scripts:
* **Create** an user
* **Query** and user



### Create a report

URL: https://h10-d03.ucc.ovgu.de/gbi-student-030/report/createReport.xsjs

HTTP method: _POST_

    {
	    "type": "Warning",
	    "description": "Short description",
	    "timestamp": 1492173458968,
	    "latitude": 49.294847580650163,
	    "longitude": 8.4039543662298506
    }

**Returns:**

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"Report successfully saved on Hana."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* Miscellaneous: HTTP Status _400 Bad Request_ with body `{"code":xxx,"message":"xxxx"}`


### Query a report

URL: https://h10-d03.ucc.ovgu.de/gbi-student-030/report/queryReport.xsjs

HTTP method: _GET_

**Returns:**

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

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User john.doe@sap.com successfully created on Hana."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User exists: HTTP Status _400 Bad Request_ with body `{"code":409,"message":"User john.doe@sap.com already exists."}`


