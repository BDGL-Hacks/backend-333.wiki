## /api/invites/respond
Allows a user to respond to an invite
* POST data
    * obj_type -- either "event" or "group"
    * obj_id -- the id of the event|group|ping object
    * accept -- if "True" or "true" then the invite is accepted. Anything else denies the invite (Providing "False" would be nice though)
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/groups/invite
Allows a user to invite other users to a group. The inviting user must be attending the group in question
* POST data
    * group -- the id of the group in question
    * invitee -- a comma separated list of people you would like to invite 
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/events/invite
Allows a user to invite other users to an event. If the event is public then the user in question must be attending the event. If the event is private then only the admin can invite users
* POST data
    * event -- the id of the event in question
    * invitee -- a comma separated list of people you would like to invite 
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False