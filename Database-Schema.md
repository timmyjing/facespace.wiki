# Users
***

<table>
    <tr>
        <th>Column Name</th>
        <th>Data Type</th>
        <th>Details</th>
    </tr>
    <tr>
        <td>id</td>
        <td>integer</td>
        <td>not null, primary key</td>
    </tr>
    <tr>
        <td>email</td>
        <td>string</td>
        <td>indexed, not null, unique</td>
    </tr>
    <tr>
        <td>first_name</td>
        <td>string</td>
        <td>not null, indexed</td>
    </tr>
    <tr>
        <td>last_name</td>
        <td>string</td>
        <td>not null, indexed</td>
    </tr>
    <tr>
        <td>password_digest</td>
        <td>string</td>
        <td>not null</td>
    </tr>
    <tr>
        <td>session_token</td>
        <td>string</td>
        <td>not null, indexed, unique</td>
    </tr>
</table>

***

# PROFILE

NOTE: Might put some information on the users table otherwise will have to create a new profile entry for someone once their user information saves. User has one profile.

<table>
    <tr>
        <th>Column Name</th>
        <th>Data Type</th>
        <th>Details</th>
    </tr>
    <tr>
        <td>id</td>
        <td>integer</td>
        <td>not null, primary key</td>
    </tr>
    <tr>
        <td>user_id</td>
        <td>integer</td>
        <td>not null, foreign key, references users, indexed, dependent destroy</td>
    </tr>
    <tr>
        <td>birth_date</td>
        <td>date</td>
        <td>not null</td>
    </tr>
    <tr>
        <td>gender</td>
        <td>string</td>
        <td>not null, inclusion in "MALE, FEMALE"</td>
    </tr>
    <tr>
        <td>bio</td>
        <td>text</td>
        <td>optional</td>
    </tr>    
    <tr>
        <td>location</td>
        <td>string</td>
        <td>optional</td>
    </tr>
    <tr>
        <td>profile_img_url</td>
        <td>string</td>
        <td>optional</td>
    </tr>
    <tr>
        <td>cover_img_url</td>
        <td>string</td>
        <td>optional</td>
    </tr>
</table>

***
# POSTS
Statuses will be posts where receiver id is the same as the author id. This makes it so that the user profile page posts will be easier to be queried for through association USER has_many received_posts. Still going through the pros and cons of having posts and comments under the same table.
<table>
    <tr>
        <th>Column Name</th>
        <th>Data Type</th>
        <th>Details</th>
    </tr>
    <tr>
        <td>id</td>
        <td>integer</td>
        <td>indexed, primary key</td>
    </tr>
    <tr>
        <td>author_id</td>
        <td>integer</td>
        <td>indexed, not null, foreign key, references users</td>
    </tr>
    <tr>
        <td>receiver_id</td>
        <td>integer</td>
        <td>indexed, can be self in order to be a user status, foreign key, references users</td>
    </tr>
    <tr>
        <td>content</td>
        <td>text</td>
        <td>not null</td>
    </tr>
</table>

***
# COMMENTS
<table>
    <tr>
        <th>Column Name</th>
        <th>Data Type</th>
        <th>Details</th>
    </tr>
    <tr>
        <td>id</td>
        <td>integer</td>
        <td>indexed, primary key</td>
    </tr>
    <tr>
        <td>author_id</td>
        <td>integer</td>
        <td>indexed, not null, foreign key, references users</td>
    </tr>
    <tr>
        <td>post_id</td>
        <td>integer</td>
        <td>indexed, null allowed, foreign key, references posts</td>
    </tr>
    <tr>
        <td>content</td>
        <td>text</td>
        <td>not null</td>
    </tr>
    <tr>
        <td>parent_comment_id</td>
        <td>integer</td>
        <td>foreign key for comments, self-joining, indexed, null if parent comment</td>
    </tr>
</table>


***

# FRIEND REQUESTS

Friend requests will be created with a status of "PENDING". This will be updated once the
requestee accepts or destroyed if the requestee declines. Once the requestee accepts, a friendship relation will
be created between the two users and the request will be destroyed.

<table>
    <tr>
        <th>Column Name</th>
        <th>Data Type</th>
        <th>Details</th>
    </tr>
            <tr>
                <td>id</td>
                <td>integer</td>
                <td>primary key, not null</td>
            </tr>
            <tr>
                <td>user_id</td>
                <td>integer</td>
                <td>indexed, not null, foreign key, references users</td>
            </tr>
            <tr>
                <td>partner_id</td>
                <td>integer</td>
                <td>indexed, not null, foreign key, references users</td>
            </tr>
            <tr>
                <td>acceptance</td>
                <td>string</td>
                <td>Initialized with "PENDING" status. Can be changed to "ACCEPTED" if other user accepts</td>
            </tr>
       </table>

***

# FRIENDSHIP

<table>
    <tr>
        <th>Column Name</th>
        <th>Data Type</th>
        <th>Details</th>
    </tr>
            <tr>
                <td>id</td>
                <td>integer</td>
                <td>primary key, not null</td>
            </tr>
            <tr>
                <td>user_id</td>
                <td>integer</td>
                <td>indexed, not null, foreign key, references users</td>
            </tr>
            <tr>
                <td>partner_id</td>
                <td>integer</td>
                <td>indexed, not null, foreign key, references users</td>
            </tr>
        </table>

***

# LIKES
[user_id, post_id] combination is unique. Might add another validation in order to prevent the user from liking their own posts. Might consider adding likes for comments too.
<table>
    <tr>
        <th>Column Name</th>
        <th>Data Type</th>
        <th>Details</th>
    </tr>
            <tr>
                <td>id</td>
                <td>integer</td>
                <td>primary key, not null</td>
            </tr>
            <tr>
                <td>user_id</td>
                <td>integer</td>
                <td>indexed, not null, foreign key</td>
            </tr>
            <tr>
                <td>post_id</td>
                <td>integer</td>
                <td>indexed, null allowed, foreign key, references posts</td>
            </tr>
            <tr>
                <td>comment_id</td>
                <td>integer</td>
                <td>indexed, null allowed, foreign key, references comments</td>
            </tr>
        </table>

***

