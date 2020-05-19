### Users

##### 1. Register new user

```
POST /users
```

##### Request

```json
{
    "email": "STRING",
    "password": "STRING",
    "name": "STRING",
    "lastName": "STRING"
}
```

##### Response: **200 OK**

##### Could fail with

- **40002** User Already created

##### 2. Login User

```
POST /users/login
```

##### Request

```json
{
    "email": "STRING",
    "password": "STRING"
}
```

##### Response: **200 OK**
##### Headers Response
- **X-Auth-Token** Access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** Refresh token for expired access token. Never expires. 

##### Could fail with

- **40001** Invalid username or password

##### 2. Refresh Access Token

```
GET /users/refresh
```

##### Headers Request

- **X-Auth-Token** Old Access Token.
- **X-Refresh-Token** Refresh token.

##### Response: **200 OK**

##### Headers Response
- **X-Auth-Token** New access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** New refresh token for expired access token. Never expires. 

##### Could fail with

- **40102** Invalid access or refresh token
