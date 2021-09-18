```js
 {
   entities: {
     user: {
        1: {
          id: 1,
          email: "Omar@gmail.com",
          first_name: "Omar",
          last_name: "Soriano",
          birthday: 01-11-1989,
         },
        2: {
          id: 2,
           email: "Rashmi@gmail.com",
           first_name: "Rashmi",
           last_name: "Tuladhar",
           birthday: 01-12-1989,
          },
        3: {
          id: 3,
          email: "Anusha@gmail.com",
          first_name: "Anusha",
          last_name: "Tuladhar",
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
           owner_id: 20
           }, 
        12: {
           id: 12,
           title: "Home B",
           price:  200,
           description: '',
           location: "Oakland, CA, US",
           bathroom: 2,
           bedroom: 4,
           owner_id: 21
           },
        13: {
           id: 13,
           title: "Home C",
           price:  300,
           description: '',
           location: "San Francisco, CA, US",
           bathroom: 2,
           bedroom: 4,
           owner_id: 22
           }
         },
     bookings: {
       01: {
         id: 1,
         user_id: 5,
         check_in: 00-00-0000,
         check_out: 00-00-0000,
         listing_id: 1,
         num_guest: 3,
         guest_id: 30
         },
       02: {
         id: 2,
         user_id: 6,
         check_in: 10-10-2021,
         check_out: 12-01-2021,
         listing_id: 1,
         num_guest: 5,
         guest_id: 31
         },
       03: {
         id: 3,
         user_id: 7,
         check_in: 10-20-2021,
         check_out: 12-03-2021,
         listing_id: 1,
         num_guest: 3,
         guest_id: 32
      }
    },
     reviews: {
       40: {
         id: 1,
         body: "",
         user_id: 1,
         listing_id: 1,
         rating: 1
       },
       41: {
         id: 2,
         body: "",
         user_id: 2,
         listing_id: 2,
         rating: 2,
      },
      42: {
        id: 3,
        body: "",
        user_id: 3,
        listing_id: 3,
        rating: 3 
      }
    },
     errors: {
       login: ["Incorrect username/password"],
       signUp: ["Password and username cannot be blank/password must be at least 6 characters long"]
       reviewForm: ["Review body cannot be blank"]
       reviewRating: ["User must pick a rating"]
       birthDate: ["Must be over 21 / birthdate must be filled out"]
      }
    },
     session: {
       currentUser: 1
     }
   }

 }

      
         
          

  
     