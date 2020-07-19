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
    "secondaryEmails" : ["STRING"],
    "favoriteRestaurants" : ["STRING"]
}
```

### 1. Register new user (RestoPass account)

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
    "user" : "USER",
    "isCreation" : "BOOLEAN"
}
```

- **X-Auth-Token** Access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** Refresh token for expired access token. Never expires. 

##### Could fail with

- **40002** User Already created

### 2. Login User (RestoPass account)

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
    "user" : "USER",
    "isCreation" : "BOOLEAN"
}
```

- **X-Auth-Token** Access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** Refresh token for expired access token. Never expires. 

##### Could fail with

- **40001** Invalid username or password

### 3. Login/Create User (Google account)

```
POST /users/login/google
```

##### Request

```json
{
    "googleToken": "STRING"
}
```

##### Response: 

```json
{
    "xAuthToken": "STRING",
    "XRefreshToken": "STRING",
    "user" : "USER",
    "isCreation" : "BOOLEAN"
}
```

- **X-Auth-Token** Access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** Refresh token for expired access token. Never expires. 

##### Could fail with

- **40006** Invalid Google verification user


### 4. Refresh Access Token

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
    "user" : "USER",
    "isCreation" : "BOOLEAN"
}
```

- **X-Auth-Token** Access token for future user actions. Expires in 10 minutes from issued.
- **X-Refresh-Token** Refresh token for expired access token. Never expires. 

##### Could fail with

- **40004** Invalid access or refresh token

### 5. Add a restaurant to user's favorites
```
POST /users/favorite/{restaurantId}
```

##### Response: 200 OK

### 6. Remove a restaurants from user's favorites
```
POST /users/unfavorite/{restaurantId}
```

##### Response: 200 OK

### 7. Edit user information
```
PATCH /users
```

##### Request

```json
{
    "name":"STRING",
    "password":"STRING",
    "secondaryEmail":"STRING",
    "lastName":"STRING"
}
```

##### Response: 200 OK

### 8. Check if user can be added to a reservation
```
POST /users/check/{userId}/{baseMembership}
```

##### Response: 200 OK

##### Could fail with

- **40401** User Not Found
- **40102** Restaurant not in User's Membership

