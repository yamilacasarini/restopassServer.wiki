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

### 3. Cancel a reservation

```
PATCH reservations/cancel/{reservationId}
```

##### Response: **200 OK**

### 4. Done reservation

```
PATCH reservations/done/{reservationId}
```

##### Response: **200 OK**

### 5. Confirm invitation

```
PATCH reservations/confirm/{reservationId}
```

##### Response: **200 OK**

### 6. Reject invitation

```
PATCH reservations/reject/{reservationId}
```

##### Response: **200 OK**

