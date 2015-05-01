## /api/groups/messages/post
This will post a message in a group's channel. User must be in group to post.
* POST Data
    * goupid
    * message
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/groups/messages/get
This will get up to 10 messages at a time from a group channel. User must be in group to receive messages.
* POST Data
    * groupid
    * messageid -- OPTIONAL. If it is supplied than the previous 10 messages to the id will be sent back. If it is not supplied then the most recent 10 messages will be sent back.
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * userID -- The id of the user that made the request
    * messages -- array
        * message
        * id
        * owner