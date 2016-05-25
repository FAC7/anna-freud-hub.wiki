```
// In backend/api/routes.js
// add all routes here, prefixed with /api/
// use filter/helper functions set up in events/ nhsUsers/ ysUsers/ directories
// which interact with eventsDB.js, nhsUserDB.js, ysUserDB.js

// routes:
// events
'/api/events' //GET all events
'/api/events/nhs/{adminId}' // GET
'/api/events/nhs/addEvent/{adminId}' // POST
'/api/events/ysu/{userId}' // GET
'/api/events/ysu/changeStatus/{eventId}/{userId}' //POST eventsDB (and ysUserDB?)

// YSusers
'/api/ysu/{userId}' // GET
'/api/ysu/addUser' // POST
'/api/ysu/update/{userId}'
// POST - update personal info or interests
// (although these could be stored locally for now?)

// NHSusers
'/api/nhs/{userId}' // GET
'/api/nhs/addUser' // POST
'/api/nhs/update/{userId}' // POST
```