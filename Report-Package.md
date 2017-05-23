The **report package** consists of 2 scripts:
* **Create** an report
* **Query** reports


### Create a report

**Description:** The app sends a report to the backend for storing it in the HANA database.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/report/createReport.xsjs

**HTTP method:** POST

**Body content:**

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


### Query reports

**Description:** Query the database for all reports and send it back to the app.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/report/queryReport.xsjs

**HTTP method:** GET

**Returns:**

Successful: HTTP Status _200 OK_ with body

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

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* Routes not found: HTTP Status _400 Bad Request_ with body `{"code":404,"message":"Routes not found."}`
* Miscellaneous: HTTP Status _400 Bad Request_ with body `{"code":xxx,"message":"xxxx"}`


