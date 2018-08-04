```javascript
  {
    entities: {
      users: {
        1: {
          id: 1,
          username: "gazap",
          img_url: "images/users/gazap.png"
        },
        2: {
          id: 2,
          username: "mary",
          img_url: "images/users/mary.png"
        }
      },
      bookings: {
        1: {
          id: 1,
          start_date: 12-14-2018,
          end_date: 12-17-2018,
          guests: 4,
          spot_id: 2,
          booker_id: 1
        },
        2: {
          id: 2,
          start_date: 09-15-2018,
          end_date: 09-18-2018,
          guests: 2,
          spot_id: 1,
          booker_id: 2
        }
      },

      spots: {
        1: {
          id: 1,
          title: "Auntie Sophia amazing B&B",
          description: "Come for the cheap price, stay for the awesome tea",
          owner_id: 5,
          spot_img_url: "images/spots/sophia.png",
          location: "Boise, Idaho",
          price: 99
        },
        2: {
          id: 2,
          title: "Al Swearengen's Saloon",
          description: "Serving the cheapest whiskey since 1855",
          owner_id: 7,
          spot_img_url: "images/spots/al.png",
          location: "Deadwood, South Dakota",
          price: 20
        }
      },

      reviews: {
        1: {
          id: 1,
          rating: 3,
          description: "I hate tea",
          reviewer_id: 9,
          spot_id: 1
        },
        2: {
          id: 2,
          rating: 5,
          description: "Damn, this is some fine whiskey",
          reviewer_id: 19,
          spot_id: 2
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