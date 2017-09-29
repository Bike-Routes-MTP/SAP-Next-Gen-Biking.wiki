The **report package** consists of 3 scripts:
* **Create** an report
* **Get** reports
* **Delete** reports


### Create a report

**Description:** The app sends a report to the backend for storing it in the HANA database.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/createReport.xsjs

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

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get reports

**Description:** Query the database for all reports and send it back to the app.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getReports.xsjs

**HTTP method:** GET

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

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Delete a report

**Description:** Given the reportId as url parameter, the script deletes a report.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/deleteReport.xsjs?reportId=33

**HTTP method:** DELETE
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_