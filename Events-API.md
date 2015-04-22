## /events/create/
Creates a new event that is owned by the logged in user.
* POST Data
    * title
    * public -- True or False (Default = True)
    * age_restrictions -- Number from 0 to 100 (Default = 0)
    * price -- Number (Default = 0)
    * location_name -- String
    * invite_list -- Comma separated list of usernames
    * time -- time in YYYYMMddhhmm format
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * id -- The id of the event if it has been created

## /events/search/

* POST Data
    * title
    * public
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

## events/picture/upload/

Associate a picture with an event.

* POST Data (should be of type multipart/form-data)
    * event -- the unique id that corresponds to the desired event
    * picture -- the picture you want to upload
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message

## events/picture/delete/

Delete the picture associated with an event.

* POST Data
    * event -- the unique id that corresponds to the desired event
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message
