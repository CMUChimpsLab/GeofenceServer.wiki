The Geofence Server is built on Node.js with express module. The server responds to the following requests:

## User
**/db/user-fetch**
* Method: GET
* Queries user information: balance
* Query Parameters: userId

**/db/user-create**
* Method: POST
* Creates or finds (and logs in) a user
* Body Parameters: userId, gcmToken


## Task
**/db/task-add**
* Method: POST
* Adds a task for other users to complete
* Body Parameters: userId, taskName, cost, expiresAt, refreshRate, locationName, lat, lng, radius, answersLeft, [[taskActions](https://github.com/CMUChimpsLab/CrowdsourcingApp/blob/master/app/src/main/java/com/dhchoi/crowdsourcingapp/activities/TaskCreateActivity.java#L393-L404)])


