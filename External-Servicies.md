Here we describe interaction we have with external servicies. 

## 1. Firebase

### Push Notifications

We use the module **Cloud Messaging** that Firebase provides to send push notifications to our users. 
We use _Data notifications_ with the following models for the _data_ field. 

**Reservation Data**
```json
{
   "title" : "STRING",
   "description" : "STRING",
   "reservationId" : "INTEGER",
   "type" : "INTEGER"
}
```

**Note:** The field _type_ may be some of CANCEL_RESERVATION, INVITE_RESERVATION, CONFIRMED_RESERVATION

**Score Data**
```json
{
   "title" : "STRING",
   "description" : "STRING",
   "restaurantId" : "INTEGER",
   "type" : "INTEGER"
}
```

**Note:** The field _type_ may be some of SCORE_EXPERIENCE

### Statics Storage 

We use the module **Storage** for our static images. Dynamically created images, such as QR for reservations, are storage in MongoDB as base 64 Strings.