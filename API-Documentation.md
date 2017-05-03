## API Documentation

| Method | Path  | Desc.  |
|:------:|:-----:|:------:|
| [**POST**](#register) | [api.herodot.world/register](#register) | Register |
| [**POST**](#authentication) | [api.herodot.world/auth](#authentication) | Authentication |
| [**GET**](#refresh-token) | [api.herodot.world/refresh](#refresh-token) | Refresh Token |
| [**GET**](#user-details) | [api.herodot.world/user](#user-details) | User Details |
| [**POST**](#create-heritage) | [api.herodot.world/heritage](#create-heritage) | Create Heritage |
| [**PUT**](#update) | [api.herodot.world/heritage](#update) | Update Heritage |
| [**GET**](#get-one) | [api.herodot.world/heritage/1](#get-one) | Get Heritage by ``id`` |
| [**GET**](#get-all) | [api.herodot.world/heritage](#get-all) | Get All Heritages |
| [**DELETE**](#delete) | [api.herodot.world/heritage/1](#delete) | Delete a Heritage by ``id`` |

## Register
**POST** ``api.herodot.world/register``

User registration.

### Request

**Header**

```
Content-Type: application/json
```

**Body**
```
{
  "username": "HerodotUser",
  "password": "herodot123",
  "email": "info@herodot.world",
  "firstname" : "Herodot",
  "lastname" : "User"
}
```

**Note :** ``firstname`` and ``lastname`` fields are **optional**. You can complete registration without providing these information.

### Response
**Status**
```
201 CREATED
```

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/0467e472e4e92cbfee61)

## Authentication
**POST** ``api.herodot.world/auth``

User login.

### Request

**Header**

```
Content-Type: application/json
```

**Body**
```
{
  "username": "HerodotUser",
  "password": "herodot123"
}
```

### Response

**Body**
```
{
  "token" : "YourJWTtokenHere"
}
```

**Status**
```
200 OK
```

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/0467e472e4e92cbfee61)

## Refresh Token
**GET** ``api.herodot.world/refresh``

Refresh token if it expires.

### Request

**Header**

```
Authorization : "YourExpiredJWTtoken"
```

### Response

**Body**
```
{
  "token" : "YourRefreshedJWTtoken"
}
```

**Status**
```
200 OK
```

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/0467e472e4e92cbfee61)

## User Details
**GET** ``api.herodot.world/user``

Gets current user's details.

### Request

**Header**

```
Authorization : "YourJWTtoken"
```

### Response

**Body**
```
{
  "username": "HerodotUser",
  "firstname": "Herodot",
  "lastname": "User",
  "email": "info@herodot.world",
  "authorities": [
    {
      "authority": "ROLE_USER"
    }
  ],
  "enabled": true
}
```

**Status**
```
200 OK
```

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/0467e472e4e92cbfee61)

## Create Heritage
**POST** ``api.herodot.world/heritage``

Creates a new heritage.

### Request

**Header**

```
Content-Type: application/json
Authorization : "YourJWTtoken"
```

**Body**
```
{
  "title" : "Heritage Test",
  "category" : "Architecture",
  "description": "Description for Heritage Test",
  "timeLocations" : ["{ 'test' : 'JSON testing' }", "{ 'another':'test'}"]
}
```

### Response

**Body**
```
{
  "id": 1,
  "userId": 1,
  "username": "HerodotUser",
  "title": "Heritage Test",
  "description": "Description for Heritage Test",
  "category": "Architecture",
  "timeLocations": [
    "{ 'test' : 'JSON testing' }",
    "{ 'another':'test'}"
  ]
}
```

**Status**
```
201 CREATED
```

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/0467e472e4e92cbfee61)