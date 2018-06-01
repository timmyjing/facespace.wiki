Frontend Routes
/signup
/login
/home home page with news feed
/users/id user profile, possibly might add string as URL

API Routes

Users
/api/users/ GET returns users for user search
/api/users POST create a new user

Posts
/api/posts/ GET returns posts involving current user (post by self or to or by friends)
/api/posts/id SHOW shows individual post
/api/posts/id DELETE deletes post if made or received by current user
/api/posts/id PATCH edits post


Comments
/api/comments/ POST create new comment
/api/comments/id DELETE destroy comment
/api/comments/id PATCH edit comment

Likes
/api/likes/ POST create like
/api/likes/:id DELETE delete like

Profile
/api/profile/id SHOW returns user profile information
/api/profile/id PATCH edit user profile information

Friendship
/friendship/ POST creates new friendship between two people
/friendship/id DELETE destroy friendship


Friend Requests
/api/friendrequests/ POST create new friend request
/api/friendrequests/:id UPDATE accept friend request
/api/friendrequests/:id DELETE reject friend request

