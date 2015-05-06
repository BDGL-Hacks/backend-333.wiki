## /api/events/create/
Creates a new event that is owned by the logged in user.
* POST Data
    * title
    * public -- True or False (Default = True)
    * age_restrictions -- Number from 0 to 100 (Default = 0)
    * price -- Number (Default = 0)
    * location_name -- String
    * invite_list -- Comma separated list of user ids
    * time -- time in YYYYMMddhhmm format
    * description -- String
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * id -- The id of the event if it has been created

## /api/events/search/

* POST Data
    * title
    * public -- 0 for private; non-zero for public
    * location
    * date -- time in YYYYMMDDhhmm format
    * description -- max 300 characters
    * age
    * price
    * category -- ??
    * description -- ??
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * results -- array
        * id
        * description
        * price
        * location
        * title
        * time
        * date_created
        * public
        * admin
            * first_name
            * last_name
            * user_name
            * id
        * invite_list
            * first_name
            * last_name
            * user_name
            * id
        * attending_list
            * first_name
            * last_name
            * user_name
            * id

## /api/events/get/

This function is meant to provide an easy way to query events that are
frequently needed by a given user. That is, events created by the user,
events the user is attending, and events the user has been invited to.

Takes a POST request that contains the parameter 'type'. 'type' should be
the type of events that are being queried. 'type' may be one of three
values: 'invited' (returns events created by the given user), 'attending'
(returns events the given user is attending), or 'created' (returned events
created by the given user). Note that the parameter may include multiple
values for type. For example, "type=attending&type=created" is a valid
request.

Returns a JSON in the form [{"accepted": true, "invited": [<JSON with
events user is invited to>], "attending": [<JSON with events the user is
attending>], "created": [<JSON with events the user created>]}]. Note that
only the requested fields will be included in the JSON (e.g. if the request
does not ask for events the user created, the events the user created will
not be returned).

* POST Data
    * type -- Sets the type of events that will be returned. May be set multiple times in the same request (see above)
* Received Data
    * accepted -- True/False
    * error -- (accepted is false) Descriptive error message
    * invited -- (if type is set to "invited") list of events the user is invited to
    * attending -- (if type is set to "attending") list of events the user is attending
    * created -- (if type is set to "created") list of event the user created

## /api/events/getid/

Lets client search for events by id. Returns the requested event if it
exists.

* POST Data
    * event -- the unique id that corresponds to the desired event
* Received Data
    * accepted -- True/False
    * error -- (if accepted false) Descriptive error message
    * groups -- (The groups associated with the event)
        * id
        * title
    * event -- (if the requested event exists) 
        * id
        * description
        * price
        * location
        * title
        * time
        * date_created
        * public
        * admin
            * first_name
            * last_name
            * user_name
            * id
        * invite_list
            * first_name
            * last_name
            * user_name
            * id
        * attending_list
            * first_name
            * last_name
            * user_name
            * id

## /api/events/getattending/

Given an event, return the users that are attending.

* POST Data
    * event -- the unique id that corresponds to the desired event
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message
    * attending_list -- a list of users going to the event

## /api/events/picture/upload/

Associate a picture with an event.

* POST Data (should be of type multipart/form-data)
    * event -- the unique id that corresponds to the desired event
    * picture -- the picture you want to upload
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message

## /api/events/picture/delete/

Delete the picture associated with an event.

* POST Data
    * event -- the unique id that corresponds to the desired event
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message
