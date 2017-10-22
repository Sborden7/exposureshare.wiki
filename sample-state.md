    {
      entities: {
        photos: {
          1: {
            id: 1,
            img_url: "http://picofnewyorkapt.jpg",
            likes: 120,
            user_id: 22,
            comment_id: [31, 32],
            current_user_likes?: true
          },
          2: {
            id: 2,
            img_url: "http://picofjobergapt.jpg",
            likes: 901,
            user_id: 21,
            comment_id: [31],
            current_user_likes?: false
          },
          3: {
            id: 3,
            img_url: "http://picoftaipeiapt.jpg",
            likes: 100304,
            user_id: 21,
            comment_id: [31],
            current_user_likes?: true

          },
          4: {
            id: 4,
            img_url: "http://picofcutebunny.jpg",
            likes: 1,
            user_id: 22,
            comment_id: [32],
            current_user_likes?: true
          },
        },
        comments: {
          31: {
          id: 31,
          body: "This is GR8 woww.",
          author_id: 21
          },
          32: {
          id: 32,
          body: "This is just the WORST.",
          author_id: 22
          }
        },
        galleries: {
          11: {
            id: 11,
            user_id: 22,
            gallery_name: "Room With A View",
            photo_ids: [1, 2, 3]
          }
        },
        users: {
          21: {
            id: 21,
            username: "Sborden27",
            img_url: "http://myprofpic.jpg"
            galleries: [11]
            photos: [2, 3]
          },
          22: {
            id: 22,
            username: "Rando666",
            img_url: "http://myprofpic666.jpg"
            galleries: []
            photos: [1, 4]
          }
        },
        ui: {,
          loading: true/false (display bar with infinity symbol if true)
          nav_status: following, activity, notification, liked, stats
        },
        errors: {
          new_session: ["Incorrect username/password combination"],
          new_image: ["Image title cannot be blank"],
          new_image: ["Image url cannot be blank"]
        },
        session: {
          id: 51,
          username: "Sborden27",
          session_token: integer,
          password_digest: string
          logged_in? true/false,
        }
      }
    }