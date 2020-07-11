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
   "membershipId" : "INTEGER",
   "membershipName" : "STRING",
   "price" : "STRING",
   "description" : "STRING"
}]
```


##### Response: **200 OK**

### 2. Get memberships

```
GET /memberships
```

##### Response: 

```json
{ "actualMembership" : {
   "name" : "STRING",
   "img" : "STRING",
   "visits" : "INTEGER",
   "membershipId" : "STRING",
   "price" : "STRING",
   "description" : "STRING"
},
 "memberships": [{
   "name" : "STRING",
   "img" : "STRING",
   "visits" : "INTEGER",
   "membershipId" : "STRING",
   "price" : "STRING",
   "description" : "STRING"
}]}
```

### 3. Update user membership

```
PATCH /memberships/users
```

##### Request: 

```json
{
   "membershipId" : "INTEGER"
}
```
##### Response: **200 OK**

### 4. Delete user membership

```
DELETE /memberships/users
```

##### Request: 

```json
{
   "membershipId" : "INTEGER"
}
```
##### Response: **200 OK**