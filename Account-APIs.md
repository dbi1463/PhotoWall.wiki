# Account APIs
- [GET /profiles](#get-profiles) Get all users' profiles
- [GET /profiles/mine](#get-profilesmine) Get my profile
- [GET /profiles/:id](#get-profilesid) Get the specific user's profile
- [GET /portraits/mine](#get-portraitsmine) Get my portrait
- [GET /portraits/:id](#get-portraitsid) Get the specific user's portrait

## GET /profiles
Get all users' profiles

### Request Headers
- `Auth-Token` with the access token as the value

### Response
- 200 Ok with all users' profiles in the `data` array
  ```json
  {
    "data": [{
      "id": "{userId}",
      "email": "{email}",
      "nickname": "{nickname}"
    }]
  }
  ```
- 401 Unauthroized if the access token in invalid

## GET /profiles/mine
Get my profile

### Request Headers
- `Auth-Token` with the access token as the value

### Response
- 200 Ok
  ```json
  {
    "data": {
      "id": "{userId}",
      "email": "{email}",
      "nickname": "{nickname}"
    }
  }
  ```
- 401 Unauthroized if the access token in invalid

## GET /profiles/:id
Get the specific user's profile

### Request Headers
- `Auth-Token` with the access token as the value

### Response
- 200 Ok
  ```json
  {
    "data": [{
      "id": "{userId}",
      "email": "{email}",
      "nickname": "{nickname}"
    }]
  }
  ```
- 401 Unauthroized if the access token in invalid

## GET /portraits/mine
Get my portrait

### Response
- 200 Ok with the portrait image binary data in the body

## GET /portraits/:id
Get the specific user's portrait

### Path Parameters
- `id` the user ID

### Response
- 200 Ok with the portrait image binary data in the body
- 404 Not Found if the user ID does not exist