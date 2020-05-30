User entity

```json
{
    "email": "STRING",
    "password": "STRING",
    "name": "STRING",
    "lastName": "STRING",
    "creditCard": "STRING",
    "visits" : "INTEGER",
    "actualMembership" : "STRING",
    "secondaryEmails" : ["STRING"]
}
```

### 1. Register new user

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

##### Response: 

```json
{
    "xAuthToken": "STRING",
    "XRefreshToken": "STRING",
    "user" : "USER"
}
```

- **X-Auth-Token** Access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** Refresh token for expired access token. Never expires. 

##### Could fail with

- **40002** User Already created

### 2. Login User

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

##### Response: 

```json
{
    "xAuthToken": "STRING",
    "XRefreshToken": "STRING",
    "user" : "USER"
}
```

- **X-Auth-Token** Access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** Refresh token for expired access token. Never expires. 

##### Could fail with

- **40001** Invalid username or password

### 3. Refresh Access Token

```
GET /users/refresh
```

##### Headers Request

- **X-Auth-Token** Old Access Token.
- **X-Refresh-Token** Refresh token.

##### Response: 

```json
{
    "xAuthToken": "STRING",
    "XRefreshToken": "STRING",
    "user" : "USER"
}
```

- **X-Auth-Token** Access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** Refresh token for expired access token. Never expires. 

##### Could fail with

- **40004** Invalid access or refresh token
