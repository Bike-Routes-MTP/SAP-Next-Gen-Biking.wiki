The **group package** consists of 5 scripts:
* **Create** a group
* **Update** group info
* **Get** groups
* **Add** friends to group
* **Delete** an user from group
* **Delete** a group


### Create a group

**Description:** Creates a new group with the group information and given members.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/createGroup.xsjs

**HTTP method:** Post

**Body content:**

    {
        "name": "Mannheim to Heidelberg",
        "datum": 1492173499999,
        "start_location": "Mannheim, N1",
        "destination": "Heidelberg, Schloss",
        "description": "We make a biking tour from Mannheim N1 to Heidelberger Castle.",
        "owner": "max.mustermann@mustermail.de",
        "private_group": 0,
        "members": [  
          "max.mustermann@mustermail.de",
          "john.doe@mustermail.de"
       ]
    }
    
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Update group info

**Description:** 

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/

**HTTP method:** Post

**Body content:**

   
**Returns:**

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User john.doe@sap.com successfully created on Hana."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User exists: HTTP Status _400 Bad Request_ with body `{"code":409,"message":"User john.doe@sap.com already exists."}`
* Internal Server Error: HTTP Status 500 Internal Server Error with body `{"code":500,"message":"Internal Server Error."}`

### Get groups

**Description:** 

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/

**HTTP method:** Post

**Body content:**

   
**Returns:**

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User john.doe@sap.com successfully created on Hana."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User exists: HTTP Status _400 Bad Request_ with body `{"code":409,"message":"User john.doe@sap.com already exists."}`
* Internal Server Error: HTTP Status 500 Internal Server Error with body `{"code":500,"message":"Internal Server Error."}`

### Add friends to group

**Description:** Adds a list of users/friends to the group.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/addFriendsToGroup.xsjs

**HTTP method:** Post

**Body content:**

    {
        "groupId": 1,
        "newMembers": [  
          "max.mustermann@mustermail.de",
          "john.doe@mustermail.de"
       ]
    }
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Delete an user from group

**Description:** Given the groupId and userId as url parameters, the script deletes an user from the given group.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/deleteUserFromGroup.xsjs?groupId=1&userID=john.doe@mustermail.de

**HTTP method:** DELETE

**Body content:**

Empty.
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Delete a group

**Description:** Given the groupId as url parameter, the script deletes a group with all the user assignments.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/deleteGroup.xsjs?groupId=1

**HTTP method:** DELETE

**Body content:**

Empty.
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_