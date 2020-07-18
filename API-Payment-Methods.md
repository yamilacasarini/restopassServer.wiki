### 1. Get User Payment

```
GET /users/payment
```
##### Response: 
```json
{ 
   "type" : "STRING",
   "holderName" : "STRING",
   "lastFourDigits" : "STRING"
}
```

### 2. Update User Payment

```
PATH /users/payment
```

##### Request

```json
{
   "type" : "STRING",
   "holderName" : "STRING",
   "lastFourDigits" : "STRING"
}
```

##### Response: **200 OK**

### 3. Delete User Payment

```
DELETE /users/payment
```

##### Response: **200 OK**