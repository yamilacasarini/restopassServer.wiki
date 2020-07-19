### 1. Register new reservation

```
POST /reservations
```

##### Request

```json
{
   "reservationId" : "STRING",
   "restaurantId" : "STRING",
   "date" : "DATE",
   "ownerUser" : "STRING",
   "qrBase64" : "STRING",
   "confirmedUsers" : "[STRING]",
   "toConfirmUsers" : "[STRING]"
}
```

##### Response: **200 OK**

##### Could fail with

- **40404** Last table already booked

### 2. Get reservation by user

```
GET reservations/
```

##### Response

```json
[{
   "reservationId" : "STRING",
   "restaurantId" : "STRING",
   "restaurantName" : "STRING",
   "img": "STRING",
   "restaurantAddress": "STRING",
   "dinners" : "INTEGER",
   "isInvitation" : "BOOLEAN",
   "date" : "DATE",
   "ownerUser" : "STRING",
   "qrBase64" : "STRING",
   "confirmedUsers" : "[STRING]",
   "toConfirmUsers" : "[STRING]"
}]
```

### 3. Get historic reservations by user

```
GET reservations/history
```

##### Response

```json
[{
   "reservationId" : "STRING",
   "restaurantId" : "STRING",
   "restaurantName" : "STRING",
   "img": "STRING",
   "restaurantAddress": "STRING",
   "dinners" : "INTEGER",
   "isInvitation" : "BOOLEAN",
   "date" : "DATE",
   "ownerUser" : "STRING",
   "qrBase64" : "STRING",
   "confirmedUsers" : "[STRING]",
   "toConfirmUsers" : "[STRING]"
}]
```

### 4. Cancel a reservation

```
PATCH reservations/cancel/{reservationId}
```

##### Response: **200 OK**

### 5. Done reservation

```
PATCH reservations/done/{reservationId}
```

##### Response: **200 OK**

### 6. Confirm invitation (from App)

```
PATCH reservations/confirm/{reservationId}
```

##### Response: **200 OK**

### 7. Confirm invitation (from Email)

```
PATCH reservations/confirm/{reservationId}/{userId}
```

##### Response: **Confirm Reservation WEB**


### 8. Reject invitation

```
PATCH reservations/reject/{reservationId}
```

##### Response: **200 OK**

