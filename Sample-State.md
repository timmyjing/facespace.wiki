<pre>
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "awesome!",
        author_id: 11,
        receiver_id: null,
        liker_ids: [],
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "sweet!",
        author_id: 25,
        receiver_id: 2,
        liker_ids: [2],
        current_user_likes: false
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
  current_user: {
  },
  friend_requests: {

  },
  ui: {
    loading: true/false
  },
  errors: {
  },
  session: { id: 2 }
}
</pre>