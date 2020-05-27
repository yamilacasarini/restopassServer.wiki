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
   "ownerUser" : "DOUBLE",
   "qrBase64" : "DOUBLE",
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
   "date" : "DATE",
   "ownerUser" : "DOUBLE",
   "qrBase64" : "DOUBLE",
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
