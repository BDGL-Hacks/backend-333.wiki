## event object
This is the json that is returned whenever an event is returned
* picture -- the url for a photo of the group
* location_name
* description
* title
* age_restrictions
* price
* time -- (eg 2015-05-06 11:30:2)
* date_created -- (eg 2015-05-06 11:30:2)
* id
* admin -- the user_profile that owns the event
    * username
    * first_name
    * last_name
    * id
* invite_list -- an array of user_profiles that are invited to the event
    * same fields as admin
* attending_list -- an array of user_profiles that are attending the event
    * same fields as admin



## /api/events/create/
Creates a new event that is owned by the logged in user. All invited users receive invites (see the invites API for more info).
* POST Data
    * title
    * time -- time in YYYYMMddhhmm format
    * public -- (Opt) True or False (Default = True)
    * age_restrictions -- (Opt) Number from 0 to 100 (Default = 0)
    * price -- (Opt) Number (Default = 0)
    * location_name -- (Opt) String
    * invite_list -- (Opt) Comma separated list of user ids
    * description -- (Opt)String
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * id -- The id of the event if it has been created

## /api/events/search/
Searches for events based on different criteria. Events are returned if the parameter is contained within the event's information (search is case-insensitive).
* POST Data
    * title -- (opt)
    * public -- (opt) 0 for private; non-zero for public
    * location -- (opt)
    * date -- (opt) time in YYYYMMDDhhmm format
    * description -- (opt) max 300 characters
    * age -- (opt)
    * price -- (opt)
    * description -- (opt)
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

This function queries a user's relevant events. It can query a combination of events created by the user,
events the user is attending, and events the user has been invited to.

* POST Data
    * type -- Sets the type of events that will be returned. May be set multiple times in the same request. Can equal 'attending', 'created', or 'invited' to return relevant events
* Received Data
    * accepted -- True/False
    * error -- (accepted is false) Descriptive error message
    * invited -- (if type is set to "invited") list of events the user is invited to
        * See the [event object](https://github.com/BDGL-Hacks/backend-333/wiki/Events-API#event-object)  to see what is returned
    * attending -- (if type is set to "attending") list of events the user is attending
        * See the [event object](https://github.com/BDGL-Hacks/backend-333/wiki/Events-API#event-object)  to see what is returned
    * created -- (if type is set to "created") list of event the user created
        * See the [event object](https://github.com/BDGL-Hacks/backend-333/wiki/Events-API#event-object) to see what is returned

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
        * See the [event object](https://github.com/BDGL-Hacks/backend-333/wiki/Events-API#event-object) to see what is returned

## /api/events/getattending/

Given an event, return the users that are attending.

* POST Data
    * event -- the unique id that corresponds to the desired event
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message
    * attending_list -- a list of users going to the event
            * first_name
            * last_name
            * user_name
            * id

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