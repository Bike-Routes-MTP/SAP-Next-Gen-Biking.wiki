The **friend package** consists of 3 scripts:
* **Send** friend request
* **Answer** friend request
* **Get** friends
* **Delete** a friend


### Send friend request

**Description:** Sends a friend request to the given user.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/sendFriendRequest.xsjs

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
* Not found: HTTP Status _404 Not Found_
* Conflict: HTTP Status _409 Conflict_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Answer friend request

**Description:** Answer a friendship request. (Accept (1) and decline (0))

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/answerFriendRequest.xsjs

**HTTP method:** POST

**Body content:**

    {
        "userId": "john.doe@mustermail.de",
        "friendId": "max.mustermann@mustermail.de",
        "status": 1
    }
    
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Get friend list

**Description:** Get all friends of the requesting user. 

Status: 0 = Requested user needs to answer; 1 = Users are friends; 2 = Pending request. The dispatcher needs to wait for an answer.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/getFriendList.xsjs?userId=max.mustermann@mustermail.de

**HTTP method:** GET
   
**Returns:**

Successful: HTTP Status _200 OK_

    {
        "friendList": [
            {
                "eMail": "john.doe@mustermail.de",
                "firstname": "John",
                "lastname": "Doe",
                "friendshipStatus": 1
            },
            {
                "eMail": "miriam.mustermann@mustermail.de",
                "firstname": "Miriam",
                "lastname": "Mustermann",
                "friendshipStatus": 2
            }
        ]
    }

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Not found: HTTP Status _404 Not Found_
* Internal Server Error: HTTP Status _500 Internal Server Error_

### Delete friend

**Description:** Delete a user from friend list.

**URL:** https://h10-d03.ucc.ovgu.de/gbi-student-030/deleteFriend.xsjs?userId=max.mustermann@mustermail.de&friendId=john.doe@mustermail.de

**HTTP method:** DELETE
   
**Returns:**

Successful: HTTP Status _200 OK_

Errors:

* Bad Request: HTTP Status _400 Bad Request_
* Internal Server Error: HTTP Status _500 Internal Server Error_