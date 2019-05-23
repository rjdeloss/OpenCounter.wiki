{
    "entities" {
        users: {
            1: {
                id: 1, 
                email: "currentuser@admin.com", 
                username: "currentUser",
                name: "Current User",
                reservationsIds: [1,2,3,4],
                favoritesIds: [1,2,3,4, ...],
                revewsIds: [1,2,3,4, ...]
            },
            // current user logged in
            // a user only has access to it's own profile
            2: {
                id: 2, 
                email: "test@admin.com", 
                username: "admin",
                name: "Test Admin",
                reservationIds: [1,2,3,4],
                restaurantIds: [1,2,3,4, ...]
            }
            // owner of the restaurant. Has access to manage multiple restaurants 
        },
        restaurants: {
            12: {
               id: 12, 
               ownerId: 2, 
               name: "Bocaditos Bistro", 
               address: "4863 Broadway",
               city: "New York",
               zip: 10034, 
               phone_number: (646) 649-4212,
               price_range: "$31 to $50",
               description: "Wine Bar, Tapas/Small Plates",
               open_time: 10:00:00,
               close_time: 23:00:00, 
               cuisine: "Brunch",
               iconUrl: "www.bocaditosbistro.com/iconImage.png"
               reviewIds: [17,12,31],
               reservationIds: [11,23,54,32]
            }
            // price range will be denoted by ranges of prices
            // icon image will be used for rendering 
        },
        reservations: {
            1: {
                id: 1, 
                user_id: 2,
                restaurant_id: 12,
                date: 07/14/2019,
                start_time: 19:15:00,
                party: 3
            }
        }, 
        reviews: {
            17: {
                id: 17,
                user_id: 1, 
                restaurant_id: 12, 
                overall_rating: 4.9,
                food_rating: 4,
                ambiance_rating: 5,
                value_rating: 4,
                review: "Great service!! I had such a wonderful birday here! Will definitely redo!"
            }
        }
        favorites: {
            1: {
                id: 1,
                user_id: 1, 
                restaurant_id: 12
            }
        }
    },
    errors: {
        login: ["incorrect username/password"],
        reservations: ["reservation is not available"],
        search: ["Oops! Something went wrong. Please search for another restaurant"]
    }, 
    ui: {
        loading: false,
    }
}