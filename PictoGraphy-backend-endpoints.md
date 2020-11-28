# Documentation of the endpoints

For testing purposes, an 'admin' user is always added with fix password 'P!ct0Gr4phy'. It can be used to check admin privileges.

## Registration

### Endpoint: POST /api/register

### Payload
```
{ 
   'username': username,
   'password': password,
   'email': email
}
```

Payload requirements:
* username should be at least 3 characters long
* username should be unique among the database (no duplicate users)
* password should be at least 8 characters long
* password should contain at least one lowercase letter
* password should contain at least one uppercase letter
* password should contain at least one number
* password should contain at least one special character
* email should contain exactly one '@'
* email should have prefix before '@'
* email should have suffix after '@'
* email should be unique among the database (no duplicate emails)

### Response

Successful response: 200 OK
Successful response body: empty

Unsuccessful response: 400 BAD

### Example valid curl call

```
curl --location --request POST 'https://localhost:3000/register' \
--header 'Content-Type: application/json' \
--data-raw '{"username": "test","password": "aaaaaaA1*", "email": "test@test"}' \
--insecure
```

### Example valid response

None.

## Login

### Endpoint: POST /api/login

### Payload
```
{ 
   'username': username,
   'password': password,
}
```

Payload requirements:
* username should be already in database
* password should match password in database

### Response

Successful response: 200 OK
Successful response body:

```
{ 
   'token': JWT token,
   'isAdmin': bool isAdmin,
}
```

Unsuccessful response: 400 BAD

### Example valid curl call

```
curl --location --request POST 'https://localhost:3000/login' \
--header 'Content-Type: application/json' \
--data-raw '{"username": "test","password": "aaaaaaA1*"}' \
--insecure
```

### Example valid response

```
{
 "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3QiLCJpc0FkbWluIjpmYWxzZSwiaWF0IjoxNjA2NTYyMDQwLCJleHAiOjE2MDY1NjQ0NDB9.r3zj85Co02nS3PbDzcB-GSkMUoEWyoSJkcB8YW0m5EM",
 "isAdmin":false
}
```

## Upload

### Endpoint: POST /api/upload

This endpoint can only be used after authentication, so the request should contain valid JWT token in the Authorization header (as Bearer token).

### Payload

The caff file.

Payload requirements:
* JWT should be valid
* JWT should contain username that exists in the database
* Caff file should be a valid Caff file (parser should parse it successfully)

### Response

Successful response: 200 OK
Successful response body:

```
{ 'caff': {
    'id': '...', //<- ObjectId
    'previewBmp': '...',  //<- string path to server static image
    'uploader': '...', //<- string username
    'creator': '...', //<- string
    'creationDate': ..., //<- Date 
    'tags': [
       'tag1', //<- string
       'tag2',
       // ...
    ]
  }
}
```

Unsuccessful response: 400 BAD

### Example valid curl call

**/home/adamk/GitProjects/PictoGraphy/CaffParser/testfiles/1.caff** part should be changed to point to valid caff file

```
curl --location --request POST 'https://localhost:3000/api/upload' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3QiLCJpc0FkbWluIjpmYWxzZSwiaWF0IjoxNjA2NTYyMDQwLCJleHAiOjE2MDY1NjQ0NDB9.r3zj85Co02nS3PbDzcB-GSkMUoEWyoSJkcB8YW0m5EM' \
--form 'caff=@"/home/adamk/GitProjects/PictoGraphy/CaffParser/testfiles/1.caff"' \
--insecure
```

### Example valid response

```
{
  "caff" {
    "id":"5fc235a2639b4f25ea0d32fb",
    "previewBmp":"/images/previews/5fc235a2639b4f25ea0d32fb_preview.bmp",
    "uploader":"test",
    "creator":"Test Creator",
    "creationDate":"2020-07-02T12:50:00.000Z",
    "tags": [
      "landscape",
      "sunset",
      "mountains"
    ]
  }
}
```


