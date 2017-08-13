The **friend package** consists of 3 scripts:
* **Add** a friend
* **Accept** a friendship
* **Get** friends
* **Delete** a friend


### Add a friend

**Description:** Adds a friend to the user.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/addFriend.xsjs

**HTTP method:** POST

**Body content:**

    {
        "userId": "max.mustermann@mustermail.de",
        "friendId": "john.doe@mustermail.de"
    }
    
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Accept a friendship

**Description:** Accept a friendship request.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/acceptFriendship.xsjs

**HTTP method:** POST

**Body content:**

    {
        "userId": "max.mustermann@mustermail.de",
        "friendId": "john.doe@mustermail.de",
        "status": 1
    }
    
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get friends

**Description:** Get all friends of a user.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getFriends.xsjs

**HTTP method:** GET
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Delete friend

**Description:** Get all groups a user is registered for.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/deleteFriend.xsjs?userId=max.mustermann@mustermail.de&friendId=john.doe@mustermail.de

**HTTP method:** DELETE
   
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
* Internal Server Error: HTTP Status _500 Internal Server Error_