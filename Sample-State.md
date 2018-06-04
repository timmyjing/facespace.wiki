<pre>
{ entities: {
   current_user: { id: 1},
   users: {
     byId:{ 1:{id: 1, first_name: "Jeff", last_name: "Party", profile_img: "dummyurl" },
            2:{id: 2, first_name: "Foo", last_name: "Bar", profile_img: "blahurl"},
            3:{id: 3, first_name: "Bar", last_name: "Foo", profile_img: "someurl"}
           },
     allIds: [1, 2, 3],
           },
   posts: {
     byId:{ 1: {id: 1, author_id: 1, receiver_id: 1, content: "Having a great day!"},
            2: {id: 2, author_id: 1, receiver_id: 2, content: "great question!"},
            3: {id: 3, author_id: 2, receiver_id: 3, content: "the shakshukah was amazing"},
            },
     allIds: [1,2,3],
   },
   comments: {
     byId:{ 1: { id:1, author_id: 3, post_id: 3, content: "kevin mccalls knows how to make some good shakshukah"},
     allIds: [1],
   },
   profile: { 3: {id: 3, user_id: 2, cover_img: "coverurl", bio: "awesome guy", location: "somewhere", gender: "male"}
   },
   likes: {
     byId:{ 1: {id: 1, user_id: 2, post_id: 2},
            2: {id: 2, user_id: 2, post_id: 1},
           },
     allIds: [1, 2],
  },
   friend_requests: {
     byId: { 1: {id:1, requester_id: 2}},
     allIds: [1]
   }
  },
  session: {
    id: 1
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [],
    posts: [],
    comments: []
  },
}
</pre>