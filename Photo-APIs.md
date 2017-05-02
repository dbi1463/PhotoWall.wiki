# Photo APIs
- [POST /photos](#post-photos) Upload a photo
- [GET /photos](#get-photos) Get photos
- [GET /photos/:id](#get-photosid) Get the full size image of the photo
- [GET /photos/:id/thumbnail](#get-photosidthumbnail) Get the thumbnail image of the photo
- [GET /nearby-photos](#get-nearby-photos) Get the nearby by photos

## POST /photos
Upload a photo

### Request Headers
- `Auth-Token` with the access token as the value
- `Geolocation` with the value `geo:{latitude}:{longitude}`

### Request Body
the image binary

### Response
- 200 Ok, note that `location` could be `null` if someone upload a photo without specifying the location
  ```json
  {
    "data": {
      "id": "{photoId}",
      "posterId": "{posterId}",
      "timestamp": 101939399,
      "location": {
        "latitude": 25.044013,
        "longitude": 121.533954
      }
    }
  }
  ```
- 401 Unauthroized if the access token in invalid

## GET /photos
Get photos

### Request Headers
- `Auth-Token` with the access token as the value

### Query Parameters
- `before` - [optional] get the photos that are earlier than the specific timestamp (ms)
- `after` - [optional] get the photos that are after the specific timestamp (ms)
- `poster` - [optional] get the photos uploaded by the specific poster

### Response
- 200 Ok with at maximum 40 filtered photos in the `data` array
  ```json
  {
    "data": [{
      "id": "{photoId}",
      "posterId": "{posterId}",
      "timestamp": 101939399,
      "location": {
        "latitude": 25.044013,
        "longitude": 121.533954
      }
    }]
  }
  ```
- 401 Unauthroized if the access token in invalid

## GET /photos/:id
Get the full size image of the photo

### Path Parameters
- `id` the photo ID

### Response
- 200 Ok with the full size image binary data
- 404 Not Found if the specific ID does not exist

## GET /photos/:id/thumbnail
Get the thumbnail image of the photo

### Path Parameters
- `id` the photo ID

### Response
- 200 Ok with the full size image binary data
- 404 Not Found if the specific ID does not exist

## GET /nearby-photos
Get the nearby by photos

### Request Headers
- `Auth-Token` with the access token as the value
- `Geolocation` with the value `geo:{latitude}:{longitude};r={radius}`

### Response
- 200 Ok with at maximum 40 nearby photos in the `data` array
  ```json
  {
    "data": [{
      "id": "{photoId}",
      "posterId": "{posterId}",
      "timestamp": 101939399,
      "location": {
        "latitude": 25.044013,
        "longitude": 121.533954
      }
    }]
  }
  ```
- 401 Unauthroized if the access token in invalid