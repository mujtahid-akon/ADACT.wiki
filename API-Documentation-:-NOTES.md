# API Documentation
### NOTES

- All the requests should supply a cookie named `PHPSESSID` which contains the session id.
- Besides the default HTTP response, every JSON outputs contain a `status` part containing `code` (also, HTTP response code) and `message` fields which can be used to determine the status/condition of the request made. Example:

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