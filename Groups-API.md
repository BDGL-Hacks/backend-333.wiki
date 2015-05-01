## /api/groups/create/
This will create a new group. Groups must be created with an event.
* POST Data
    * event_ids -- Comma separated list of ids
    * invite_list -- Comma separated list of user emails
    * title -- The string for the group's title
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/groups/addevent
This will add events to the group  
* POST data
    * group -- the id of the group to be added to
    * eventIDs -- a comma separated list of events that should be added

## /api/groups/getid/
Gets all of the information from a group's id. Requires that the logged in user is attending the group.
* POST Data
    * id
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * title
    * events -- array
        * time
        * location_name
        * id
        * title
    * members -- array
        * first_name
        * last_name
        * username
        * id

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
