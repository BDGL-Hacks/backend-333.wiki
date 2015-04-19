Welcome to the backend-333 wiki!

### TODO

GET ON PIVOTAL TRACKER

#### Events
* Document /events/get/
* [CONFLICT] Have events.to_dict actually return a json-able dict!!
* Create /events/getid or allow to search id in /events/get
* Limit the amount of events received
* [Opt] Limit the number of people received in events search
* Create /events/respondinvite
* Make visible the groups that are attending event (/events/get/)
    * This one is actually really hard. Should we make it only show the groups that the user is attending that is attending the event? Should we show all groups? Should we show all attending people? Do people need to attend the EVENT to be attending or just a group that is attending the event?
* [Opt] Create /events/getattending

### Groups
* Create /groups/respondinvite
* Create /groups/get
    * Have this use the full events.to_dict()

### Users
* Create /user/notifications

### Extra
* Look at google/apple maps for event locations/event searching
* Check for event/group end date and update db using cronjob to ensure that events correctly marked as active
* [IMPORTANT] Get an SSL Cert from apple for push requests

### DONE
* Have events creation include description -- David
* Have events search respect private
* Have events creation have public as default