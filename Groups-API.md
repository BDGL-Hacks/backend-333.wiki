## /groups/create/
This will create a new group. Groups must be created with an event.
* POST Data
    * event_ids -- Comma separated list of ids
    * invite_list -- Comma separated list of user emails
    * group_name -- The string for the group's title
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /groups/getid/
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

