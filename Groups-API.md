## /api/groups/create/
This will create a new group. Groups must be created with an event.
* POST Data
    * event_ids -- Comma separated list of ids
    * invite_list -- Comma separated list of user ids
    * title -- The string for the group's title
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/groups/addevent/
This will add events to the group  
* POST data
    * group -- the id of the group to be added to
    * eventIDs -- a comma separated list of events that should be added

## /api/groups/currentevent/
This will change the current event for either an individual or the group. The group's event can only be changed by the group's admin.

TODO: This should also send out push notifications to everyone in that group and set the statuses.
* POST data
    * group -- the id of the group
    * event -- the id of the event that you would like to be current
    * personal -- True if only changing the personal current event, false or left out if otherwise
## /api/groups/status/
This will change the status for your user for a specific group. Note that a user's "status" corresponds to his/her current location. So this function takes the event that the user is going to and updates the user's other information (i.e. indicator) accordingly.
* POST data
    * group -- the id of the group
    * event -- the id of the event the user is now going to.
* Received data
    * accepted -- true/false
    * error -- (if accepted is false) descriptive error message.

## /api/groups/getid/
Gets all of the information from a group's id. Requires that the logged in user is attending the group.
* POST Data
    * id
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * user_id -- the id of the user requesting the group
    * group
        * title
        * is_admin -- True or False
        * events -- array
            * time
            * location_name
            * id
            * title
        * created_by
            * first_name
            * last_name
            * username
            * id
            * group_status
                * status
                * indicator
        * members -- array
            * first_name
            * last_name
            * username
            * id
            * group_status
                * status
                * indicator

## /api/groups/ping/get/

Return all the pings for a given group.

* POST Data
    * group -- The id of the desired group
* Received Data
    * accepted -- True/False
    * error -- (accepted is false) a descriptive error message.
    * pings -- array
        * user -- standard set of user information (name, id, email, etc.)
        * response -- True/False. How the user responded. Defaults to False.

## /api/groups/ping/send/

Send ping to a user. Once the ping is sent, the user is send a push notification and the user's indicator is set to RED until the user has a positive response.

* POST Data
    * user -- the id of the user that the ping should go to
    * group -- the id of the group that the user is a part of
* Received Data
    * accepted -- True/False
    * error -- (if accepted is false) a descriptive error message

## /api/groups/ping/respond/

Respond to a ping.

* POST Data
    * group -- the group the user received the ping from
    * response -- True/False (accepted "True" or "true" and all else is considered false)
* Received Data
    * accepted -- True/False
    * error -- (accepted is false) a descriptive error message

## /api/groups/picture/upload/

Associate a picture with a group.

* POST Data (should be of type multipart/form-data)
    * group -- the unique id that corresponds to the desired group
    * picture -- the picture you want to upload
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message

## /api/groups/picture/delete/

Delete the picture associated with a group.

* POST Data
    * group -- the unique id that corresponds to the desired event
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message
