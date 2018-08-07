```javascript
  {
    entities: {
      users: {
        1: {
          id: 1,
          username: "gazap",
          imgUrl: "images/users/gazap.png"
        },
        2: {
          id: 2,
          username: "mary",
          imgUrl: "images/users/mary.png"
        }
      },
      bookings: {
        1: {
          id: 1,
          startDate: 12-14-2018,
          endDate: 12-17-2018,
          numGuests: 4,
          spoId: 2,
          bookeId: 1
        },
        2: {
          id: 2,
          startDate: 09-15-2018,
          endDate: 09-18-2018,
          numGuests: 2,
          spoId: 1,
          bookeId: 2
        }
      },

      spots: {
        1: {
          id: 1,
          title: "Auntie Sophia amazing B&B",
          description: "Come for the cheap price, stay for the awesome tea",
          owneId: 5,
          imgUrl: "images/spots/sophia.png",
          location: "Boise, Idaho",
          price: 99.5
        },
        2: {
          id: 2,
          title: "Al Swearengen's Saloon",
          description: "Serving the cheapest whiskey since 1855",
          ownerId: 7,
          imgUrl: "images/spots/al.png",
          location: "Deadwood, South Dakota",
          price: 20
        }
      },

      reviews: {
        1: {
          id: 1,
          rating: 3,
          description: "I hate tea",
          reviewerId: 9,
          spotId: 1
        },
        2: {
          id: 2,
          rating: 5,
          description: "Damn, this is some fine whiskey",
          reviewerId: 19,
          spotId: 2
        }
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Invalid Credentials"],
      reviewForm: ["Description cannot be blank"]
    },
    session: { currentUserId: 3}
  }

```