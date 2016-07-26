The Geofence Server is built on Node.js with express module. 

The server responds to the following requests on port 3000:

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
* Body Parameters: userId, taskName, cost, expiresAt, refreshRate, locationName, lat, lng, radius, answersLeft, [[taskActions](https://github.com/CMUChimpsLab/CrowdsourcingApp/blob/master/app/src/main/java/com/dhchoi/crowdsourcingapp/activities/TaskCreateActivity.java#L393-L404)]

**/db/task-respond**
* Method: POST
* Submits a response to a task
* Body Parameters: userId, taskId, [[taskResponses](https://github.com/CMUChimpsLab/CrowdsourcingApp/blob/master/app/src/main/java/com/dhchoi/crowdsourcingapp/activities/TaskCompleteActivity.java#L242-L263)]

**/db/task-sync**
* Method: GET
* Syncs changes between local storage and server database, returns a change log
* Query Parameters: lastUpdated

**/db/task-fetch**
* Method: GET
* Pulls a single task from server
* Query Parameters: taskId

**/db/task-deactivate/{taskId}**
* Method: GET
* Deactivate a task

**/db/task-delete/{taskId}**
* Method: GET
* Delete a task permanently

**/db/response-fetch**
* Method: GET
* Fetch all responses to a task
* Query Parameters: taskId

[Back](https://github.com/CMUChimpsLab/GeofenceServer/wiki/)