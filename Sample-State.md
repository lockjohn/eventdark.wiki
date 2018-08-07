```java
{
  Entities: {
    Events: {
      1: {
        id: 1,
        event_name: "Summer Fan-ceee Fest",
        organizer_id: 111,
        date: 8/7/2018,
        time: 20:00,
        location: "Palo Alto, CA",
        description: "Fancy dinner with a fancy hand fan!",
        price: 159.99,
        capacity: 25,
        event_type: "Outdoors",
        category: "Arts",
      },
      2: {
        id: 2,
        event_name: "Solo party",
        organizer_id: 11,
        date: 9/1/2018,
        time: 00:00,
        location: "Nowhere, Ca",
        description: "this is a solo party and you can't come",
        price: 0,
        available: false,
        event_type: "Party",
        category: "Music",
      },
    },
    Registrations: {
      1: {
        id: 1,
        event_id: 2,
        attendee_id: 111
      },
      2: {
        id: 2,
        event_id: 1,
        attendee_id: 111
      }
      3: {
        id: 3,
        event_id: 1,
        attendee_id: 275
      }
    },
    Bookmarks:{
      1: {
        id: 10,
        event_id: 2,
        attendee_id: 111,
      }
    },
    Users: {
      111: {
        id: 111,
        username: "fancy_diner",
        email: "gourmet@gmail.com",
        description: "I throw fancy dinner parties, only fancy people allowed!"
      },
      275: {
        id: 275,
        username: "blue_moon",
        email: "bluemoon@moon.com",
        description: ""
      }
    }
  },
  Ui: {
    loading: true/false
  },
  Errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Please fill out all required fields"],
  },
  Session: { currentUserId: 275 }
}
```
