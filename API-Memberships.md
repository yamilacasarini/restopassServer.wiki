### 1. Register new membership

```
POST /memberships
```

##### Request

```json
[{
   "name" : "STRING",
   "img" : "STRING",
   "visits" : "INTEGER",
   "membershipId" : "STRING",
   "price" : "STRING",
   "description" : "STRING"
}]
```

**Note:** The field membershipId accept some of BASE,GOLD,PLATINUM.

##### Response: **200 OK**

### 2. Get memberships

```
GET /memberships
```

##### Response: 

```json
[{
   "name" : "STRING",
   "img" : "STRING",
   "visits" : "INTEGER",
   "membershipId" : "STRING",
   "price" : "STRING",
   "description" : "STRING"
}]
```

### 3. Update user membership

```
PATCH /memberships/users
```

##### Request: 

```json
[{
   "membershipId" : "STRING",
}]
```

**Note:** The field membershipId accept some of BASE,GOLD,PLATINUM.

##### Response: **200 OK**