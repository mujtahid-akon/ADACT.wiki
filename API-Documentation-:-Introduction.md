# API Documentation
### Introduction
- All the requests should supply a cookie named `PHPSESSID` which contains the session id.
- Besides the default HTTP response, every JSON output contain a `status` part containing `status.code` (`Integer`) (also, HTTP response code) and `status.message` (`String`) fields which can be used to determine the status/condition of the request made. Example:

  ```json
  {
      "status": {
          "code": 200,
          "message": "Login success."
      }
  }
  ```

- An error code of `400 Bad Request` will be returned if it is attempted to find something that is unavailable.

- In this documentation, `.` (dot) notation will be used to denote members and `[]` notation will be used to denote arrays. Examples:
    - The example above can be represented as `status.code` and `status.message`
    - The snippet below can be represented as `projects[].id`, `projects[].status.code` and `projects[].status.message`.

      ```json
      {
          "projects": [
              {
                  "id": 10,
                  "status": {
                      "code": 2,
                      "message": "Queued"
                  }
              }
          ]
      }
      ```

- The entire documentation will skip the default `status` part.
- Data types: `Integer`, `Float`, `String`, `Boolean`, and `Array` (for JSON array), `Object` (for JSON object)

    | Data type | Equivalent in C
    | --------- | ---------------
    | `Integer` | `short`, `int` or `long long`
    | `Float`   | `float` (precision level up to 4 digits)
    | `String`  | `char[]`
    | `Boolean` | `short` (`bool` in C++)
    | `Array`   | `(type)[]` (`type` = data type, including structures)
    | `Object`  | `struct`

    *NOTE: For any kind of `Integer` type ID, use `long long`. You can use `short` for any other `Integer` type data.*