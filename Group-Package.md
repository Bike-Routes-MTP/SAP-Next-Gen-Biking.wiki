The **group package** consists of 5 scripts:
* **Create** a group
* **Update** group info
* **Get** groups
* **Add** friend to group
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
          "max.mustermann@mustermail.de"",
          "john.doe@mustermail.de"
       ]
    }
    
**Returns:**

Successful: HTTP Status _200 OK_ with body `{"code":201,"message":"User john.doe@sap.com successfully created on Hana."}`

Errors:

* Empty Body: HTTP Status _400 Bad Request_ with body `{"code":0,"message":"No JSON data in the body."}`
* Invalid JSON: HTTP Status _400 Bad Request_ with body `{"code":400,"message":"Invalid JSON."}`
* User exists: HTTP Status _400 Bad Request_ with body `{"code":409,"message":"User john.doe@sap.com already exists."}`
* Internal Server Error: HTTP Status 500 Internal Server Error with body `{"code":500,"message":"Internal Server Error."}`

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

### Add friend to group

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

### Delete a group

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