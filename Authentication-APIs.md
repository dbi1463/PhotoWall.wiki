# Authentication APIs
- [POST /accounts](#post-accounts) Register a new account
- [POST /authentications](#post-authentications) Login
- [DELETE /authentications/mine](#delete-authenticationsmine) Logout

## POST /accounts
Register a new account

### Request Body
```json
{
  "email": "{email}",
  "nickname": "{nickname}",
  "password": "SHA1(plain password)"
}
```

### Response
- 200 Ok with the token in the `Auth-Token` header
  ```json
  {
    "data": {
      "id": "{userId}",
      "email": "{email}",
      "nickname": "{nickname}"
    }
  }
  ```
- 400 Bad Request if the format of the request body is invalid

## POST /authentications
Login

### Request Headers
- `Authentication` with value `Basic Base64(email:SHA1(plain password))`

### Response
- 200 Ok with the token in the `Auth-Token` header
  ```json
  {
    "data": {
      "id": "{userId}",
      "email": "{email}",
      "nickname": "{nickname}"
    }
  }
  ```
- 400 Bad Request if the email and the password do not match

## DELETE /authentications/mine
Logout

### Request Header
- `Auth-Token` with the access token as the value

### Response
- 200 Ok
- 401 Unauthorized if the access token in the header is invalid