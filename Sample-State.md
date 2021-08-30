```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "bobjohnson@gmail.com",
        first_name: "Bob",
        last_name: "Johnson"
      },
      2: {
        id: 2,
        email: "amystone@gmail.com",
        first_name: "Amy",
        last_name: "Susan"
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "Hot Wings",
        address: " 123 Wings St San Francisco CA 00000",
        phoneNumber: 111-222-3333,
        hours: "Monday-Sunday 11:30am - 11:30pm",
        website: "",
        paymentOption: "Visa, MasterCard, AMEX, DISCOVER, Apple Pay ",
        priceRange: "Visa, MasterCard, AMEX, DISCOVER, Apple Pay ",
        diningStyle: "",
        cuisines: "Barbecue",
        neighborhood: "",
        parkingDetails: "2nd Avenue/Main st "
      },
      2: {
        id: 1,
        name: "Hot Wings",
        address: " 123 Wings St San Francisco CA 00000",
        phoneNumber: 111-222-3333,
        hours: "Monday-Sunday 11:30am - 11:30pm",
        website: "",
        paymentOption: "Visa, MasterCard, AMEX, DISCOVER, Apple Pay ",
        priceRange: "Visa, MasterCard, AMEX, DISCOVER, Apple Pay ",
        diningStyle: "",
        cuisines: "Barbecue",
        neighborhood: "",
        parkingDetails: "2nd Avenue/Main st "
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "Good Service, Good Food, Good Vibes",
        rating: 5,
        userId: 2,
        restaurantId: 2
      },
      2: {
        id: 2,
        body: "Steak was overcooked, but drinks were delicious ",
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
    ui: {
      modal: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      signup: ["Username already taken", "Password must be at least 6 characters"]
    },
    session: { currentUserId: 1 }
  }
}
```