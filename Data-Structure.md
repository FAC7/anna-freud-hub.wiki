Possible data structure. I am unsure as to whether the users and the admins need passwords. Also not sure how we are going to verify which admin created which event so we can grant them authorisation to update it.

```
DB = {
  events: { 
    eventId: {  
      title: 'string',
      description: 'string',
      address: 'string',
      postCode: 'string',
      geoLocation: [ 'string', 'string' ]
      date: 'string', 
      time: 'string',
      imageUrl: 'string',
      creatorId: 'string',
      creatorFirstName: 'string',
      creatorLastName: 'string',
      creatorEmail: 'string',
      attending: [ 'string', 'string', ... ], // userIds
      categories: [ 'string', 'string', ... ],
      eventId: 'string'
    },
    eventId: {
      ...
    },
    ... 
  },
  users: {
    userId: {
      firstName: 'string',
      lastName: 'string',
      email: 'string',
      DOB: 'number',
      postCode: 'string',
      interests: [ 'string', 'string', ... ],
      ( eventsAttending: [ 'string', 'string', ... ] // eventId ) ----- not sure maybe remove?
    },
    userId: {
      ...
    },
    ... 
  },
  admins: {
    adminId: {
      firstName: 'string',
      lastName: 'string',
      email: 'string',
      password: 'string',
      eventsCreated: [ 'string', 'string', ... ]
    },
    adminId: {
      ...
    },
    ...
  }
}
```    