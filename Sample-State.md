```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "bobjohnson@gmail.com",
        first_name: "Bob",
        last_name: "Johnson",
        primary_location: "New York / Tri-State Area"
      },
      2: {
        id: 2,
        email: "amysusan@gmail.com",
        first_name: "Amy",
        last_name: "Susan",
        primary_location: "New York / Tri-State Area"
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "Serra by Birreria",
        address: "200 Fifth Avenue New York, NY 10010",
        phoneNumber: (212) 725-3866,
        hours: "Monday-Sunday 11:30am - 9:30pm",
        paymentOption: "AMEX, Discover, MasterCard, Visa",
        priceRange: "$50 and over",
        diningStyle: "Fine Dining",
        cuisine: "Italian, Farm-to-table, Cocktail Bar",
        neighborhood: "Gramercy / Flatiron",
        parkingDetails: "Street Parking",
        description: "Serra by Birreria located in NY"
      },
      2: {
        id: 1,
        name: "Wokuni",
        address: "327 Lexington Ave New York, NY 10016",
        phoneNumber: 2124471212,
        hours: "Monday-Sunday 5:00pm - 9:45pm",
        paymentOption: "Visa, MasterCard, AMEX, DISCOVER, Apple Pay ",
        priceRange: "$31 to $50",
        diningStyle: "Casual Dining",
        cuisine: "Japanese",
        neighborhood: "Murray Hill",
        parkingDetails: "None"
        description: "A Japanese restaurant"
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "Good vibe, great service!",
        rating: 5,
        userId: 2,
        restaurantId: 2
      },
      2: {
        id: 2,
        body: "Had to wait long even though I had a reservation",
        rating: 3,
        userId: 1,
        restaurantId: 7
      }
    },
    reservations: {
      1: {
        id: 1,
        partySize: 2,
        date: 10-10-2021,
        time: 6:00pm,
        restaurantId:2
      },
      2: {
        id: 2,
        partySize: 6,
        date: 10-12-2021,
        time: 5:30pm,
        restaurantId:4
      }
    },
  },
  ui: {
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Email already taken", "Password must be at least 6 characters"]
  },
  session: { currentUserId: 1 }
}
```