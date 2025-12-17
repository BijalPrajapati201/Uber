# Backend API Documentation

## Endpoint: `/users/register`

### Description

This endpoint is used to register a new user in the system. It accepts user details in the request body and creates a new user record in the database.

### Method

`POST`

### Request Body

The request body should be in JSON format and include the following fields:

| Field      | Type   | Required | Description                                    |
| ---------- | ------ | -------- | ---------------------------------------------- |
| `name`     | String | Yes      | The full name of the user.                     |
| `email`    | String | Yes      | The email address of the user. Must be unique. |
| `password` | String | Yes      | The password for the user account.             |

### Response

#### Success Response

- **Status Code:** `201 Created`
- **Body:**
  ```json
  {
    "message": "User registered successfully",
    "user": {
      "id": "<user_id>",
      "name": "<user_name>",
      "email": "<user_email>"
    }
  }
  ```

#### Error Responses

- **Status Code:** `400 Bad Request`

  - **Reason:** Missing or invalid fields in the request body.
  - **Body:**
    ```json
    {
      "error": "Invalid input data"
    }
    ```

- **Status Code:** `409 Conflict`

  - **Reason:** Email already exists.
  - **Body:**
    ```json
    {
      "error": "Email already in use"
    }
    ```

- **Status Code:** `500 Internal Server Error`
  - **Reason:** Unexpected server error.
  - **Body:**
    ```json
    {
      "error": "An error occurred while processing your request"
    }
    ```

## Endpoint: `/users/login`

### Description

This endpoint is used to authenticate a user and log them into the system. It validates the provided credentials and returns an authentication token upon success.

### Method

`POST`

### Request Body

The request body should be in JSON format and include the following fields:

| Field      | Type   | Required | Description                        |
| ---------- | ------ | -------- | ---------------------------------- |
| `email`    | String | Yes      | The email address of the user.     |
| `password` | String | Yes      | The password for the user account. |

### Response

#### Success Response

- **Status Code:** `200 OK`
- **Body:**
  ```json
  {
    "message": "Login successful",
    "user": {
      "id": "<user_id>",
      "name": "<user_name>",
      "email": "<user_email>"
    },
    "token": "<auth_token>"
  }
  ```

#### Error Responses

- **Status Code:** `400 Bad Request`

  - **Reason:** Missing or invalid fields in the request body.
  - **Body:**
    ```json
    {
      "error": "Invalid input data"
    }
    ```

- **Status Code:** `401 Unauthorized`

  - **Reason:** Invalid email or password.
  - **Body:**
    ```json
    {
      "error": "Invalid email or password"
    }
    ```

- **Status Code:** `500 Internal Server Error`
  - **Reason:** Unexpected server error.
  - **Body:**
    ```json
    {
      "error": "An error occurred while processing your request"
    }
    ```
