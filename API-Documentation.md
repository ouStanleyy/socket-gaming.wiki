## DATABASE SCHEMA

![socket-gaming](https://user-images.githubusercontent.com/97637598/207757495-ddcaf093-34ff-415e-b969-50d4896324cf.png)

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require the current user to have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/auth
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "username": "Demo_User",
      "is_online": True
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/auth/login
  - Headers:
    - Content-Type: application/json
  - Body:
    - Credential can be email or username

    ```json
    {
      "credential": "Demo_User",
      "password": "password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "username": "Demo_User",
      "is_online": True
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Username is required",
        "password": "Password is required"
      }
    }
    ```

### Log Out a User

Logs out a current user and returns successful message.

- Require Authentication: true
- Request

  - Method: DELETE
  - URL: /api/session/logout
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body

    ```json
    {
      "message": "Successfully logged out"
    }
    ```

- Error Response

  - No current user logged in
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "No user currently logged in"
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users/signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "username": "Test_User",
      "password": "password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "username": "Test_User",
      "is_online": True
    }
    ```

- Error response: User already exists with the specified email or username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "username": "Username is required",
        "password": "Password has to be between 6 - 15 characters"
      }
    }
    ```

## ROOMS

### Get all Rooms of the Current User

Returns all rooms of the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/rooms
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Rooms": [
        {
          "id": 1,
          "user": {
            "id": 2,
            "user_name": "Test_User",
            "is_online": True
          },
          "messages": [{
            "id": 1,
            "user_id": 2,
            "room_id": 1,
            "message": "message",
            "time_sent": "2022-12-15 20:00:00"
          }]
        }
      ]
    }
    ```

### Get all Posts of Current User's Following

Returns all posts of Current User's following.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/posts/following
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "user_id": 1,
          "caption": "Enjoy rounds of tennis with a tight-nit group of people on the water facing the Brooklyn Bridge. Singles or doubles.",
          "show_like_count": true,
          "allow_comments": true,
          "location": "New York City",
          "created_at": "2021-11-19 20:39:36",
          "expires_at": null,
          "num_of_comments": 12,
          "media": [
            {
              "id": 1,
              "url": "image url",
              "post_id": 1
            },
            {
              "id": 2,
              "url": "video url",
              "post_id": 1
            }
          ],
          "likes": [
            {
              "id": 1,
              "post_id": 1,
              "user_id": 3
            }
          ]
        }
      ]
    }
    ```

### Get details of a Post specified by id

Returns the details of a post specified by its id.

- Require Authentication: true
- Require Authorization: Post must belong to a Public User Profile or Current user is a follower of the user
- Request

  - Method: GET
  - URL: /api/posts/\<int:post_id>
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "caption": "Enjoy rounds of tennis with a tight-nit group of people on the water facing the Brooklyn Bridge. Singles or doubles.",
      "show_like_count": true,
      "allow_comments": true,
      "location": "New York City",
      "created_at": "2021-11-19 20:39:36",
      "media": [
        {
          "id": 1,
          "url": "image url",
          "post_id": 1
        },
        {
          "id": 2,
          "url": "video url",
          "post_id": 1
        }
      ],
      "likes": [
        {
          "id": 1,
          "post_id": 1,
          "user_id": 3
        }
      ],
      "comments": [
        {
          "id": 1,
          "user_id": 1,
          "post_id": 1,
          "comment": "Hello World"
        }
      ]
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Post

Creates and returns a new post.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/posts
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "caption": "Evening Tennis on the Water",
      "location": "Detroit",
      "show_like_count": true,
      "allow_comments": true,
      "media": [
        {
          "url": "image url",
          "mediable_type": "image"
        },
        {
          "url": "video url",
          "mediable_type": "video"
        }
      ]
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "caption": "Evening Tennis on the Water",
      "location": "Detroit",
      "is_story" false,
      "show_like_count": true,
      "allow_comments": true,
      "media": [
        {
          "url": "image url",
          "post_id": 1
        },
        {
          "url": "video url",
          "post_id": 1
        }
      ],
      "created_at": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "caption": "Caption must be 2200 characters or less",
        "media": "Invalid url"
      }
    }
    ```

### Edit a Post

Edit a post by id.

- Require Authentication: true
- Require Authorization: Post must belong to Current User
- Request

  - Method: PUT
  - URL: /api/posts/\<int:post_id>
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "caption": "Editing the caption",
      "location": "New York City",
      "show_like_count": false,
      "allow_comments": false
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "caption": "Editing the caption",
      "location": "New York City",
      "show_like_count": false,
      "allow_comments": false
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "caption": "Caption must be 2200 characters or less",
        "media": "Invalid url"
      }
    }
    ```

### Delete a Post

Delete a post by id.

- Require Authentication: true
- Require proper authorization: Post must belong to Current User
- Request

  - Method: DELETE
  - URL: /api/posts/\<int:post_id>
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully Deleted"
    }
    ```

- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

## USERS

### Get all Users

Gets and returns all Users.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Users": [
        {
          "id": 1,
          "full_name": "John Smith",
          "username": "JSmith",
          "profile_picture": "image url",
          "is_verified": False
        }
      ]
    }
    ```

### Get User detail by id

Gets and returns a user by id.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/users/\<int:user_id>
  - Body: none

- Successful Response: If User profile is public OR if current user is a follower

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "full_name": "John Smith",
      "username": "JSmith",
      "bio": "Bio for user, John Smith",
      "is_verified": false,
      "is_private": false,
      "num_of_followers": 13,
      "num_of_following": 24,
      "profile_picture": "image url",
      "posts": [
        {
          "id": 1,
          "num_of_likes": 3,
          "num_of_comments": 6,
          "preview_media": "image url",
          "num_of_media": 2
        }
      ]
    }
    ```

- Successful Response: If User profile is private AND if current user is not a follower

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "full_name": "John Smith",
      "username": "JSmith",
      "bio": "Bio for user, John Smith",
      "is_verified": false,
      "is_private": false,
      "num_of_followers": 13,
      "num_of_following": 24,
      "num_of_posts": 34,
      "profile_picture": "image url"
    }
    ```

- Error response: Couldn't find a User with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User couldn't be found"
    }
    ```

### Edit Current User Profile

Edit the current user's profile

- Require Authentication: true
- Require Authorization: Must be the current user
- Request

  - Method: PUT
  - URL: /api/users/profile
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "full_name": "John Doe",
      "username": "JDoe",
      "phone_number": "222-222-2222",
      "email": "john_doe@email.com",
      "gender": "Female",
      "bio": "Editing current user's bio",
      "is_private": true,
      "profile_picture": "image url"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "full_name": "John Doe",
      "username": "JDoe",
      "phone_number": "222-222-2222",
      "email": "john_doe@email.com",
      "gender": "Female",
      "bio": "Editing current user's bio",
      "is_private": true,
      "profile_picture": "image url"
    }
    ```

- Body Validation

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists",
        "full_name": "Name is required",
        "bio": "Bio must be less than 150 characters"
      }
    }
    ```

### Delete Current User Profile

Delete the current user profile.

- Require Authentication: true
- Require Authorization: Profile must be belong to current user
- Request

  - Method: DELETE
  - URL: /api/users/profile
  - Body: None

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Deleted Successfully"
  }
  ```

## COMMENTS

### Create a new Comment for a Post specified by Id

Creates and returns a new comment for a post specified by id.

- Require Authentication: true
- Require Authorization: Post must belong to a Public User Profile or Current user is a follower of the user
- Request

  - Method: POST
  - URL: /api/posts/\<int:post_id>/comments
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "comment": "User 1's comment on Post 1"
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "id": 1,
    "post_id": 1,
    "user_id": 1,
    "comment": "User 1's comment on Post 1"
  }
  ```

- Error response: Couldn't find a post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "comment": "Comment must be 2200 characters or less"
      }
    }
    ```

### Get all Comments of a Post specified by id

Get all comments of a post specified by its id

- Require Authentication: true
- Require Authorization: Post must belong to a Public User Profile or Current user is a follower of the user
- Request

  - Method: GET
  - URL: /api/posts/\<int:post_id>/comments
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "Comments": [
      {
        "id": 1,
        "post_id": 1,
        "user_id": 1,
        "comment": "User 1's comment on Post 1"
      }
    ]
  }
  ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a comment

Deletes a comment of a post.

- Require Authentication: true
- Require Authorization: User must be the owner of the post or the comment

  - Method: DELETE
  - URL: /api/comments/\<int:comment_id>
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Successfully deleted"
  }
  ```


## Replies

### Create a new Reply for a Comment specified by Id

Creates and returns a new reply for a comment specified by id.

- Require Authentication: true
- Require Authorization: Post must belong to a Public User Profile or Current user is a follower of the user
- Request

  - Method: POST
  - URL: /api/comments/\<int:comment_id>/replies
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "reply": "User 1's reply on Comment 1"
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "id": 1,
    "user_id": 1,
    "comment_id": 1,
    "reply": "User 1's reply on Comment 1"
  }
  ```

- Error response: Couldn't find a Comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "reply": "Reply must be 2200 characters or less"
      }
    }
    ```

### Get all replies of a Comment specified by id

Get all replies of a comment specified by its id

- Require Authentication: true
- Require Authorization: Post must belong to a Public User Profile or Current user is a follower of the user
- Request

  - Method: GET
  - URL: /api/comments/\<int:comment_id>/replies
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "Replies": [
      {
        "id": 1,
        "user_id": 1,
        "comment_id": 1,
        "reply": "User 1's reply on Comment 1"
      }
    ]
  }
  ```

- Error response: Couldn't find a Comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a reply

Deletes a reply of a comment.

- Require Authentication: true
- Require Authorization: User must be the owner of the post or the comment

  - Method: DELETE
  - URL: /api/replies/\<int:reply_id>
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Successfully deleted"
  }
  ```


## LIKES

### Get all Likes of a Post specified by id

Returns all the likes of a post specified by id

- Require Authentication: true
- Require Authorization: Post must belong to a Public User Profile or Current user is a follower of the user
- Request

  - Method: GET
  - URL: /api/posts/\<int:post_id>/likes
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Likes": [
        {
          "id": 1,
          "post_id": 1,
          "user_id": 1
        }
      ]
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

### Create a Like for a Post specified by its Id

Create a like for a post specified by its id

- Require Authentication: true
- Require Authorization: Post must belong to a Public User Profile or Current user is a follower of the user
- Request

  - Method: POST
  - URL: /api/posts/\<int:post_id>/likes
  - Body: None

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "post_id": 1,
      "user_id": 1
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

### Delete a Like for a Post specified by its Id

Deletes a like for a post specified by its id

- Require Authentication: true
- Require Authorization: Like must belong to current user
- Request

  - Method: DELETE
  - URL: /api/posts/\<int:post_id>/likes
  - Body: None

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully Deleted"
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

## FOLLOWS

### Get all Follows of a user specified by id

Gets and returns all follows of a user specified by id.

- Require Authentication: true
- Require Authorization:

  - User id is the current user: Shows all follows including pending
  - User id is NOT the current user: Shows only non pending follows
  - User Profile must be Public or Current User is a follower

- Request

  - Method: GET
  - URL: /api/users/\<int:user_id>/follows

- Successful Response: If User id is the Current User

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Follows": [
        {
          "id": 1,
          "follower_id": 1,
          "following_id": 2,
          "is_pending": True
        }
      ]
    }
    ```

- Successful Response: If User id is NOT the Current User

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Follows": [
        {
          "id": 1,
          "follower_id": 1,
          "following_id": 2,
          "is_pending": False
        }
      ]
    }
    ```

- Error response: Couldn't find a User with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User couldn't be found"
    }
    ```

### Follow a User

Creates a follow between Current User and User specified by id.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/users/\<int:user_id>/follows
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response: If User Profile is set to Private

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "follower_id": 1,
      "following_id": 2,
      "is_pending": True
    }
    ```

- Successful Response: If User Profile is set to Public

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "follower_id": 1,
      "following_id": 2,
      "is_pending": False
    }
    ```

- Error response: Request already sent

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Request is already pending"
    }
    ```

- Error response: Current User is already a follower

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User is already a follower"
    }
    ```

- Error response: Current User cannot follow self

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User cannot follow self"
    }
    ```

### Accept a Follow request

Accepts a following request

- Require Authentication: true
- Require Authorization: Request must be for Current User
- Request

  - Method: PUT
  - URL: /api/follows/\<int:follow_id>
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "follower_id": 1,
      "following_id": 2,
      "is_pending": False
    }
    ```

- Error response: Couldn't find a Follow with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Follow couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Follow

Delete a follow

- Require Authentication: true
- Require Authorization:

  - Current User is the follower: Undo pending request or unfollow
  - Current User is the following: Reject request or remove follower

- Request

  - Method: DELETE
  - URL: /api/follows/\<int:follow_id>
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a Follow with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Follow couldn't be found",
      "statusCode": 404
    }
    ```