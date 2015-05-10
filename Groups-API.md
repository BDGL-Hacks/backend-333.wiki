## group object
This is the fields that are returned whenever a group object is returned in json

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
        * members -- array of user_profiles
            * first_name
            * last_name
            * username
            * id
            * group_status -- the user's status information
                * status -- the event that the user is at
                    * id
                    * title
                    * admin -- the admin of the group, a typical user object
                    * location_name
                    * time 
                * indicator -- a number to indicate the user's status (0 = green, 1 = yellow, 2 = red)

## /api/groups/create/
This will create a new group. Groups must be created with an event.
All users in invite_list will be sent invites (see invite API for more info).

* POST Data
    * event_ids -- Comma separated list of ids
    * title -- The string for the group's title
    * invite_list -- (opt) Comma separated list of user ids
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/groups/addevent/
This will add events to a group.

* POST data
    * group -- the id of the group to be added to
    * eventIDs -- a comma separated list of events that should be added
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/groups/currentevent/
This will change the current event for either an individual or the group. The group's event can only be changed by the group's admin.

* POST data
    * group -- the id of the group
    * event -- the id of the event that you would like to be current
    * personal -- 'True' or 'true' if only changing the personal current event, false or left out if otherwise
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/groups/status/
This will change the status for your user for a specific group. Note that a user's "status" corresponds to his/her current location. So this function takes the event that the user is going to and updates the user's other information (i.e. indicator) accordingly.

* POST data
    * group -- the id of the group
    * event -- the id of the event the user is now going to.
* Received data
    * accepted -- true/false
    * error -- (if accepted is false) descriptive error message.

## /api/groups/get/

Get all relevant groups for a user. Takes one parameter, "type", which can be set to "attending", "invited", or "created". Note that the parameter may include multiple
values for type. For example, "type=attending&type=created" is a valid
request.

Note that only the requested fields will be included in the JSON (e.g. if the request
does not ask for events the user created, the events the user created will
not be returned).

* POST Data
    * type -- The type of group you wish to receive
* Received Data
    * accepted -- True/False
    * error -- (accepted is false) a descriptive error message
    * attending -- list of groups user is attending
        * See the [group object](https://github.com/BDGL-Hacks/backend-333/wiki/Groups-API#group-object)  to see what is returned
    * invited -- list of groups the user is invited to
        * See the [group object](https://github.com/BDGL-Hacks/backend-333/wiki/Groups-API#group-object)  to see what is returned
    * created -- list of groups the user created
        * See the [group object](https://github.com/BDGL-Hacks/backend-333/wiki/Groups-API#group-object)  to see what is returned

## /api/groups/getid/

Gets all of the information from a group's id. Requires that the logged in user is attending the group.
* POST Data
    * id
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * user_id -- the id of the user requesting the group
    * group
        * See the [group object](https://github.com/BDGL-Hacks/backend-333/wiki/Groups-API#group-object)  to see what is returned

## /api/groups/ping/get/

Return all the pings for a given group.

* POST Data
    * group -- The id of the desired group
* Received Data
    * accepted -- True/False
    * error -- (accepted is false) a descriptive error message.
    * pings -- array
        * user -- standard set of user information (name, id, email, etc.)
        * group -- id of the group the ping belongs to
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
