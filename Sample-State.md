```js
 {
    entities: {
      user: {
          1: {
            id: 1,
            email: "Omar@gmail.com",
            firstName: "Omar",
            lastName: "Soriano",
            birthday: 01-11-1989,
          },
          2: {
            id: 2,
            email: "Rashmi@gmail.com",
            firstName: "Rashmi",
            lastName: "Tuladhar",
            birthday: 01-12-1989,
            },
          3: {
            id: 3,
            email: "Anusha@gmail.com",
            firstName: "Anusha",
            lastName: "Tuladhar",
            birthday: 01-13-1989,
          }
        },
      
      listings: {
          11: {
            id: 11,
            title: "Home A",
            price:  100,
            description: '',
            location: "Alameda, CA, US",
            bathroom: 2,
            bedroom: 4,
            ownerId: 20
            }, 
          12: {
            id: 12,
            title: "Home B",
            price:  200,
            description: '',
            location: "Oakland, CA, US",
            bathroom: 2,
            bedroom: 4,
            ownerId: 21
            },
          13: {
            id: 13,
            title: "Home C",
            price:  300,
            description: '',
            location: "San Francisco, CA, US",
            bathroom: 2,
            bedroom: 4,
            ownerId: 22
            }
          },
      bookings: {
        01: {
          id: 1,
          userId: 5,
          checkIn: 00-00-0000,
          checkOut: 00-00-0000,
          listingId: 1,
          numGuest: 3,
          guestId: 30
          },
        02: {
          id: 2,
          userId: 6,
          checkIn: 10-10-2021,
          checkOut: 12-01-2021,
          listingId: 1,
          numGuest: 5,
          guestId: 31
          },
        03: {
          id: 3,
          userId: 7,
          checkIn: 10-20-2021,
          checkOut: 12-03-2021,
          listingId: 1,
          numGuest: 3,
          guestId: 32
        }
      },
      reviews: {
        40: {
          id: 1,
          body: "",
          userId: 1,
          listingId: 1,
          rating: 1
        },
        41: {
          id: 2,
          body: "",
          userId: 2,
          listingId: 2,
          rating: 2,
        },
        42: {
          id: 3,
          body: "",
          userId: 3,
          listingId: 3,
          rating: 3 
        }
      }
    },
    errors: {
        logIn: "Incorrect username/password",
        signUp: "Password and username cannot be blank/password must be at least 6 characters long",
        reviewForm: "Review body cannot be blank",
        reviewRating: "User must pick a rating",
        birthDate: "Must be over 21 / birthdate must be filled out"
      },
    session: {
        currentUser: 1
    }

 }
```;
         
          

  
     