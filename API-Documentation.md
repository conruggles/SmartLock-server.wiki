# RESTful API Documentation

The server is just a REST API, and doesn't serve any content. This documentation goes over each endpoint, the parameters, and what they return.

## Table of Contents
* [Error Codes](#error-codes)
* [Endpoints](#endpoints)
  * [/login](#/login)
  * [/signup](#/signup)
  * [/add_user_to_lock](#/add_user_to_lock)
  * [/num_inside_users](#/num_inside_users)
  * [/open_lock](#/open_lock)
  * [/close_lock](#/close_lock)

## Error Codes
Defined as `[err_cd]` in this documentation, a successful response will always have an error code of `0`, and other codes are as follows:
* `1` error code represents an SQL error, and probably shouldn't be explicitly shown to the client as most of the time this will come from incorrect SQL syntax.
* `2` error code represents a non-fatal error that should be returned to the user, as they will be due to user error.

## Endpoints
### /login
* Method
  * `POST`
* URL Parameters
  * `email=[string]`
  * `password=[string]` limited to a length of 50
* Success Response
  * ```
    {
      "error": 0, 
      "data": {
        "user_id": [user_id], 
        "locks": [
          {
            "lock_id": [lock_id]
          },
          {
            "lock_id": [lock_id]
          },
          ...
        ]
      }
    }

* Error Response
  * `{ "error": [err_cd], "data": [string] }`

### /signup
* Method
  * `POST`
* URL Parameters
  * `email=[string]`
  * `password=[string]` limited to a length of 50
* Success Response
  * ```
    {
      "error": 0, 
      "data": {
        "user_id": [user_id], 
        "locks": [
          {
            "lock_id": [lock_id]
          },
          {
            "lock_id": [lock_id]
          },
          ...
        ]
      }
    }

* Error Response
  * `{ "error": [err_cd], "data": [string] }`

### /add_user_to_lock
* Method
  * `POST`
* URL Parameters
  * `owner_id=[integer]`
  * `user_id=[integer]`
  * `lock_id=[integer]`
* Success Response
  * `{ "error": 0, "data": [string] }`
  * Should be shown to the user as a success message
* Error Response
  * `{ "error": [err_cd], "data": [string] }`

### /num_inside_users
* Method
  * `GET`
* URL Parameters
  * None
* Success Response
  * `{ "error": 0, "data": [integer] }`
* Error Response
  * `{ "error": [err_cd], "data": [string] }`

### /open_lock
* Method
  * `POST`
* URL Parameters
  * `user_id=[integer]`
  * `lock_id=[integer]`
* Success Response
  * `{ "error": 0, "data": "Success" }`
* Error Response
  * `{ "error": [err_cd], "data": [string] }`

### /close_lock
* Method
  * `POST`
* URL Parameters
  * `user_id=[integer]`
  * `lock_id=[integer]`
* Success Response
  * `{ "error": 0, "data": "Success" }`
* Error Response
  * `{ "error": [err_cd], "data": [string] }`