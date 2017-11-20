# Sample State
    {
      entities : {
        events : {
          1: {
            id: 1,
            name: "Jay-Z",
            date: "2017-12-16 20:00 GMT",
            details: "Jay-Z Tickets",
            venue: "Oracle Arena"
          }
        },
        tickets: {
          1: {
            event_id: 1,
            price: 120,
            category: "Section C",
          }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect email"],
        form: ["Name cannot be blank"]
      },
      session: {
        currentUser: {
           id: 12,
           first_name: "Aaron",
           last_name: "S",
           email: "as@gmail.com",
           ticket_ids: [1],
           event_ids_likes: [1],
           selling_ticket_ids: [2, 4]
        }
      }
    }
            