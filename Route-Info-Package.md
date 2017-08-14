The route info package consists of 2 scripts:

* **Get last week** statistics
* **Get last month** statistics


### Get last week statistics

**Description:** Get the user statistics (distance, calories) for the last 7 days.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getWeekStatistics.xsjs?email=max.mustermann@mustermail.de

**HTTP method:** GET
   
**Returns:**

Successful: HTTP Status _200 OK_


Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get last month statistics

**Description:** Get the user statistics (distance, calories) for the last 30/31 days.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getMonthStatistics.xsjs?email=max.mustermann@mustermail.de

**HTTP method:** GET
   
**Returns:**

Successful: HTTP Status _200 OK_


Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_