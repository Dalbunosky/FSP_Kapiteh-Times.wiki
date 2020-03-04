```{
entities : {
    meetups : {
        byId : {
            "meetup1" : {
                id : "meetup1",
                time : "6th January, 2020 7PM",
                location : "Louie's Bar, 55 Stevenson St, San Francisco, CA 94105",
                host_id : "user103",
                capacity : 5,
                attendee : []
            },
            "meetup2" : {
                id : "meetup2",
                time : "17th January, 2020 3PM",
                location : "Hopper, 825 Battery St, San Francisco, CA94111",
                host_id : "user102",
                capacity : 3,
                attendee : ["user101", "user103"]
            }
        },
        allIds : ["meetup1", "meetup2"]
    },
    users : {
        byId : {
            "user101" : {
                id : user101,
                email : "User-1@heroku.com",
                nickname : "User 1",
            },
            "102" : {
                id : user102,
                email : "User-2@heroku.com",
                nickname : "User 2",
            },
            "103" : {
                id : user103,
                email : "User-3@heroku.com",
                nickname : "User 3",
            }
        },
        allIds : ["user101", "user102", "user103"]
    }
},
session : {
    current_user : "user101",
    session_token : "34567yrtfdFGHNGYTREfdvgtr564TRSDAdft5"
},
errors : {
    xxx : "",
    xxx : "",
}
}