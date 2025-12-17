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

This endpoint is used to authenticate a user and log them into the system. It verifies the provided credentials and returns an authentication token upon successful login.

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

- **Status Code:** `400 Bad Request`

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

## Endpoint: /users/profile

### Description

This endpoint retrieves the profile information of the authenticated user. It requires a valid authentication token.

### Method

`GET`

### Headers

| Header          | Type   | Required | Description                                                                  |
| --------------- | ------ | -------- | ---------------------------------------------------------------------------- |
| `Authorization` | String | Yes      | Bearer token obtained from login/register endpoint. Format: `Bearer <token>` |

### Response

#### Success Response

- **Status Code:** `200 OK`
- **Body:**
  ```json
  {
    "id": "<user_id>",
    "firstname": "<first_name>",
    "lastname": "<last_name>",
    "email": "<user_email>"
  }
  ```

#### Error Responses

- **Status Code:** `401 Unauthorized`

  - **Reason:** Missing or invalid authentication token.
  - **Body:**
    ```json
    {
      "error": "Unauthorized"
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

---

## Endpoint: /users/logout

### Description

This endpoint logs out the authenticated user by blacklisting the authentication token and clearing the token cookie or header.

### Method

`GET`

### Headers

| Header          | Type   | Required | Description                                                                  |
| --------------- | ------ | -------- | ---------------------------------------------------------------------------- |
| `Authorization` | String | Yes      | Bearer token obtained from login/register endpoint. Format: `Bearer <token>` |

### Response

#### Success Response

- **Status Code:** `200 OK`
- **Body:**
  ```json
  {
    "message": "Logged out successfully"
  }
  ```

#### Error Responses

- **Status Code:** `401 Unauthorized`

  - **Reason:** Missing or invalid authentication token.
  - **Body:**
    ```json
    {
      "error": "Unauthorized"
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
