# Frontend Routes
***

* <code>/signup</code> user creation page
* <code>/login</code> login form
* <code>/home</code> home page with news feed
* <code>/users/id</code> user profile, possibly might add string as URL

# API Endpoints

## Users
* <code>/api/users</code> GET returns users for user search
* <code>/api/users</code> POST create a new user

## Posts
* <code>/api/posts/</code> GET returns posts involving current user (post by self or to or by friends)
* <code>/api/posts/id</code> SHOW returns individual post by id
* <code>/api/posts/id</code> DELETE deletes post if made or received by current user
* <code>/api/posts/id</code> PATCH edits post content

## Session
* <code>/api/session</code> POST create a new login
* <code>/api/session</code> DELETE logout

## Comments
* <code>/api/comments/</code> POST create new comment
* <code>/api/comments/id</code> DELETE destroy comment
* <code>/api/comments/id</code> PATCH edit comment

## Likes
* <code>/api/likes/</code> POST create like
* <code>/api/likes/id</code> DELETE delete like

## Profile
* <code>/api/profile/id</code> SHOW returns user profile information
* <code>/api/profile/id</code> PATCH edit user profile information


## Friend Requests
* <code>/api/friend_requests/</code> POST create new friend request
* <code>/api/friend_requests/id</code> PATCH accept friend request
* <code>/api/friend_requests/id</code> DELETE reject friend request

# Back-End Routes

***

## Friendship
* <code>/friendship/</code> POST creates new friendship between two people
* <code>/friendship/id</code> DELETE destroy friendship

