The statistics package consists of 1 scripts:

* **Get last 4 weeks** statistics


### Get last 4 weeks statistics

**Description:** Get the aggregated user statistics (distance, calories) for the last 7 days.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/get4WeeksStatistics.xsjs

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
    "days": [
        "Tue Aug 22 2017",
        "Mon Aug 21 2017",
        "Sun Aug 20 2017",
        "Sat Aug 19 2017",
        "Fri Aug 18 2017",
        "Thu Aug 17 2017",
        "Wed Aug 16 2017",
        "Tue Aug 15 2017",
        "Mon Aug 14 2017",
        "Sun Aug 13 2017",
        "Sat Aug 12 2017",
        "Fri Aug 11 2017",
        "Thu Aug 10 2017",
        "Wed Aug 09 2017",
        "Tue Aug 08 2017",
        "Mon Aug 07 2017",
        "Sun Aug 06 2017",
        "Sat Aug 05 2017",
        "Fri Aug 04 2017",
        "Thu Aug 03 2017",
        "Wed Aug 02 2017",
        "Tue Aug 01 2017",
        "Mon Jul 31 2017",
        "Sun Jul 30 2017",
        "Sat Jul 29 2017",
        "Fri Jul 28 2017",
        "Thu Jul 27 2017",
        "Wed Jul 26 2017"
    ],
    "distance": [
        0,
        147,
        300,
        19,
        18,
        17,
        16,
        15,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ],
    "calories": [
        0,
        6000,
        3000,
        3000,
        3000,
        3000,
        3000,
        3000,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ]
    }

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_