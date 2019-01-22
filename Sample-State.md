``` JSON
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Blue Fin",
        address: "1567 Broadway,
        city: "New York,
        state: "NY",
        zipcode: "10036",
        price: "$31 to $50"
      },
    },
    users: {
      1: {
        id: 1,
        email: "nbassell@gmail.com",
        reservationIds: [3, 10],
        favoriteRestaurantIds: [3, 6, 14],       
      },
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 18,
        rating: 5,
        body: "Absolutely delightful time. Great service and great food."
      },
      2: {
        id: 2,
        userId: 4,
        restaurantId: 18,
        rating: 5,
        body: "Great food and a great vibe!!"
      },
    },
    reservations: {
     1: {
       id: 1,
       userId: 1
       reservationSize: 4,
       restaurantId: 18,
       startTime: '18:00:00',
       date: '05/05/2019'
       partySize: 2,
     },
    cuisines: {
     1: {
       id: 8,
       name: "Seafood",
       restaurantId: 18,
     },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    restaurantSearch: ["Search field cannot be blank"],
    reservation: ["Reservation could not be made. Please try again"]
  },
  session: {
    currentUserId: 48
  }
}