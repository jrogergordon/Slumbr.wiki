


{

  entities: {

    posts: {

      1: {

        id: 1,

        body: "Well ain't you precious",

        author_id: 1,

      },

      2: {

        id: 2,

        body: "Tomato Tomato Potato Potato",

        author_id: 2,

      },

      3: {

        id: 3,

        body: "beep boop meep moop",

        author_id: 1,

      }

    },

    users: {

      1: {

        id: 1,

        username: "Wonderwall_is_good", 
      
      },

      2: {

        id: 2,

        username: "I_drink_therefore_I_Wink",

      }

    },

    likes: {

        1: {

           id: 1, 

           liker_id: 2,

           post_id: 1

        }

    }

  },
  ui: {

    loading: true/false,

    modal: true/false

  },
  errors: {

    login: ["Incorrect username/password combination"],

    postForm: ["Post body cannot be blank"],

  },

  session: { currentUserId: 1 }

}