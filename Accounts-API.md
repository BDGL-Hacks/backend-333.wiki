## /api/users/register/
Posting here with create a new user with your information. It will NOT log you in as that user (see /api/users/login).
* POST Data
    * email -- must be unique
    * first_name
    * last_name
    * password
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/users/login/
A post request here will log the user in. Being logged is a requirement for receiving any other data. Login is remembered by a cookie put on the local machine.
* POST Data
    * username -- the email used to register
    * password
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False

## /api/users/search
Will search through all users and return one's who has a match in their first name, lastname, or email for each of the search queries separated by spaces in the 'search' POST data.
* POST Data
    * search -- space separated search query
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * results -- array
        * username
        * first_name
        * last_name
        * id
        * picture -- the url for the user's photo

## /api/users/batch
Will the first 10 user_profiles in the database
* POST Data -- None
* Received Data
    * accepted -- True or False
    * error -- Explanation of why Accepted would be False
    * results -- array of returned users
        * username
        * first_name
        * last_name
        * id

## /api/users/picture/upload/

Associate a picture with a user.

* POST Data (should be of type multipart/form-data)
    * picture -- the picture you want to upload
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message

## /api/users/picture/delete/

Delete the picture associated with a user.

* POST Data
    * None
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message

## /api/users/ping/get

Gets all pings associated with the user

* POST Data
    * None
* Received Data
    * accepted -- true or false
    * error -- (accepted is false) a descriptive error message
    * pings -- array
        * user -- a user_profile object
            * username
            * first_name
            * last_name
            * id
            * picture -- the url of the user's photo
        * group -- the group id of the ping
        * response -- true or false, how the user responded to the ping