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
            "profile_picture": "url",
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

### Create a Room

Creates a new room for current user and user specified by id. If room already exists between users, return existing room.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/rooms
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user_id": 2,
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
      "user": {
        "id": 2,
        "user_name": "Test_User",
        "profile_picture": "url",
        "is_online": True
      },
      "messages": []
    }
    ```