The route info package consists of 2 scripts:

* **Get last week** statistics
* **Get last month** statistics


### Get last week statistics

**Description:** Get the aggregated user statistics (distance, calories) for the last 7 days.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getWeekStatistics.xsjs

**HTTP method:** POST

**Body content:**

    {  
       "routeIds": [  
          500,
          400,
          350,
          19,
          18,
          17,
          16,
          15,
          14
       ]
    }
   
**Returns:**

Successful: HTTP Status _200 OK_

    {
        "distance": [
            {
                "Mon Aug 21 2017": 147,
                "Sun Aug 20 2017": 300,
                "Sat Aug 19 2017": 19,
                "Fri Aug 18 2017": 18,
                "Thu Aug 17 2017": 17,
                "Wed Aug 16 2017": 16,
                "Tue Aug 15 2017": 15
            }
        ],
        "calories": [
            {
                "Mon Aug 21 2017": 6000,
                "Sun Aug 20 2017": 3000,
                "Sat Aug 19 2017": 3000,
                "Fri Aug 18 2017": 3000,
                "Thu Aug 17 2017": 3000,
                "Wed Aug 16 2017": 3000,
                "Tue Aug 15 2017": 3000
            }
        ]
    }

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get last month statistics

**Description:** Get the aggregated user statistics (distance, calories) for the last 30/31 days.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getMonthStatistics.xsjs

**HTTP method:** POST
   
**Body content:**

    {  
       "routeIds": [  
          500,
          400,
          350,
          19,
          18,
          17,
          16,
          15,
          14
       ]
    }

**Returns:**


Successful: HTTP Status _200 OK_



Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_