# API Documentation

### `POST: /api/login`
Allows the user to log in to the system

#### _Parameters:_
- `email` : The email address of the user
- `pass` : Password of the user for the email address

#### _Status Codes:_
- `200` : Login success
- `401` : Invalid email or password, or insufficient argument(s) supplied
- `403` : Account is locked, or already logged in
