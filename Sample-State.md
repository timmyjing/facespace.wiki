<pre>
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        author_id: 11,
        receiver_id: null,
        liker_ids: [],
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        author_id: 25,
        receiver_id: 2,
        liker_ids: [2],
        current_user_likes: true
      }
    },
    users: {
      1: {
        id: 1,
        first_name: "Jeff",
        last_name: "Wilson",
        img_url: "someurl"
      }
      2: {
        id: 2,        
        first_name: "Wayne",
        last_name: "Peterson",
        img_url: "someurl"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { id: 1 }
}
</pre>