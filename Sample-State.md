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
        parkingDetails: "None",
        description: "A Japanese restaurant"
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 2,
        restaurantId: 2,
        rating_overall: 5,
        rating_food: 5,
        rating_service: 5,
        rating_ambience: 5,
        rating_value: 4,
        noise_level: 2,
        body: "Good vibe, great service!"
      },
      2: {
        id: 2,
        userId: 1,
        restaurantId: 7,
        rating_overall: 5,
        rating_food: 5,
        rating_service: 5,
        rating_ambience: 5,
        rating_value: 4,
        noise_level: 2,
        body: "Had to wait long even though I had a reservation"
      }
    },
    reservations: {
      1: {
        id: 1,
        userId: 5,
        restaurantId:2,
        phoneNumber: 1234567890,
        email: "thisismyemail@gmail.com",
        partySize: 2,
        date: 10-10-2021,
        time: 6:00pm,
        special_request: "none"
      },
      2: {
        id: 2,
        userId: 3,
        restaurantId:4,
        phoneNumber: 0987654321,
        email: "email@gmail.com",
        partySize: 6,
        date: 10-12-2021,
        time: 5:30pm,
        special_request: "A booth seat please."
      }
    },
    favorites: {
      1: {
        id: 1,
        userId: 5,
        restaurantId: 2,
      },
      2: {
        id: 2,
        userId: 1,
        restaurantId: 3,
      }
    }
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