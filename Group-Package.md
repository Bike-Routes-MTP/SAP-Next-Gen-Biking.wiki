The **group package** consists of 6 scripts:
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
        "startLocation": "Mannheim, N1",
        "destination": "Heidelberg, Schloss",
        "description": "We make a biking tour from Mannheim N1 to Heidelberger Castle.",
        "owner": "max.mustermann@mustermail.de",
        "privateGroup": 0,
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

**Description:** Updates the information of an existing group. Only possible as a group owner.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/updateGroupInfo.xsjs

**HTTP method:** Post

**Body content:**

     {
        "groupId": 1,
        "name": "Mannheim to Heidelberg",
        "datum": 1492173499999,
        "startLocation": "Mannheim, N1",
        "destination": "Heidelberg, Schloss",
        "description": "Different description.",
        "privateGroup": 0
    }
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get groups

**Description:** Get all groups a user is registered for.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getGroups.xsjs?email=max.mustermann@mustermail.de

**HTTP method:** GET
   
**Returns:**

Successful: HTTP Status _200 OK_

    {
        "groups": [
            {
                "members": [
                    {
                        "email": "max.mustermann@mustermail.de",
                        "firstname": "Max",
                        "lastname": "Mustermann"
                    }
                ],
                "groupId": 18,
                "name": "Gruppe X",
                "datum": "2017-04-14T10:38:19.999Z",
                "startLocation": "Mannheim",
                "destination": "Heidelberg",
                "description": "Wir fahren nach Heidelberg mit dem Fahrrad.",
                "owner": "max.mustermann@mustermail.de",
                "privateGroup": 0
            },
            {
                "members": [
                    {
                        "email": "max.mustermann@mustermail.de",
                        "firstname": "Max",
                        "lastname": "Mustermann"
                    },
                    {
                        "email": "john.doe@mustermail.de",
                        "firstname": "Bartosz",
                        "lastname": "Wilkusz"
                    }
                ],
                "groupId": 12,
                "name": "Heidelberg to Mannheim",
                "datum": "2017-04-14T10:38:19.999Z",
                "startLocation": "Heidelberg, HBF",
                "destination": "Mannheim, HBF",
                "description": "Different description.",
                "owner": "max.mustermann@mustermail.de",
                "privateGroup": 1
            }
        ]
    }

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Not found: HTTP Status _404 Not Found_
* Internal Server Error: HTTP Status _500 Internal Server Error_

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
* Groups not found: HTTP Status _404 Not Found_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Delete an user from group

**Description:** Given the groupId and userId as url parameters, the script deletes an user from the given group.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/deleteUserFromGroup.xsjs?groupId=1&userID=john.doe@mustermail.de

**HTTP method:** DELETE
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Delete a group

**Description:** Given the groupId as url parameter, the script deletes a group with all the user assignments.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/deleteGroup.xsjs?groupId=1

**HTTP method:** DELETE
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_