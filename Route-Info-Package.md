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
        "distance":
            {
                "Mon Aug 21 2017": 147,
                "Sun Aug 20 2017": 300,
                "Sat Aug 19 2017": 19,
                "Fri Aug 18 2017": 18,
                "Thu Aug 17 2017": 17,
                "Wed Aug 16 2017": 16,
                "Tue Aug 15 2017": 15
            },
        "calories":
            {
                "Mon Aug 21 2017": 6000,
                "Sun Aug 20 2017": 3000,
                "Sat Aug 19 2017": 3000,
                "Fri Aug 18 2017": 3000,
                "Thu Aug 17 2017": 3000,
                "Wed Aug 16 2017": 3000,
                "Tue Aug 15 2017": 3000
            }
    }

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get last month statistics

**Description:** Get the aggregated user statistics (distance, calories) for the last 30 days.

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

    {
        "distance": {
            "Tue Aug 22 2017": 0,
            "Mon Aug 21 2017": 147,
            "Sun Aug 20 2017": 300,
            "Sat Aug 19 2017": 19,
            "Fri Aug 18 2017": 18,
            "Thu Aug 17 2017": 17,
            "Wed Aug 16 2017": 16,
            "Tue Aug 15 2017": 15,
            "Mon Aug 14 2017": 0,
            "Sun Aug 13 2017": 0,
            "Sat Aug 12 2017": 0,
            "Fri Aug 11 2017": 0,
            "Thu Aug 10 2017": 0,
            "Wed Aug 09 2017": 0,
            "Tue Aug 08 2017": 0,
            "Mon Aug 07 2017": 0,
            "Sun Aug 06 2017": 0,
            "Sat Aug 05 2017": 0,
            "Fri Aug 04 2017": 0,
            "Thu Aug 03 2017": 0,
            "Wed Aug 02 2017": 0,
            "Tue Aug 01 2017": 0,
            "Mon Jul 31 2017": 0,
            "Sun Jul 30 2017": 0,
            "Sat Jul 29 2017": 0,
            "Fri Jul 28 2017": 0,
            "Thu Jul 27 2017": 0,
            "Wed Jul 26 2017": 0,
            "Tue Jul 25 2017": 0,
            "Mon Jul 24 2017": 0
        },
        "calories": {
            "Tue Aug 22 2017": 0,
            "Mon Aug 21 2017": 6000,
            "Sun Aug 20 2017": 3000,
            "Sat Aug 19 2017": 3000,
            "Fri Aug 18 2017": 3000,
            "Thu Aug 17 2017": 3000,
            "Wed Aug 16 2017": 3000,
            "Tue Aug 15 2017": 3000,
            "Mon Aug 14 2017": 0,
            "Sun Aug 13 2017": 0,
            "Sat Aug 12 2017": 0,
            "Fri Aug 11 2017": 0,
            "Thu Aug 10 2017": 0,
            "Wed Aug 09 2017": 0,
            "Tue Aug 08 2017": 0,
            "Mon Aug 07 2017": 0,
            "Sun Aug 06 2017": 0,
            "Sat Aug 05 2017": 0,
            "Fri Aug 04 2017": 0,
            "Thu Aug 03 2017": 0,
            "Wed Aug 02 2017": 0,
            "Tue Aug 01 2017": 0,
            "Mon Jul 31 2017": 0,
            "Sun Jul 30 2017": 0,
            "Sat Jul 29 2017": 0,
            "Fri Jul 28 2017": 0,
            "Thu Jul 27 2017": 0,
            "Wed Jul 26 2017": 0,
            "Tue Jul 25 2017": 0,
            "Mon Jul 24 2017": 0
        }
    }


Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_