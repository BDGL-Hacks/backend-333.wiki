## /invites/respond
Allows a user to respond to an invite
* POST data
    * obj_type -- either "event" or "group"
    * obj_id -- the id of the event|group object
    * accept -- if "True" or "true" then it is accepted. Anything else denies the invite
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False