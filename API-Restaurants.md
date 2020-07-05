Restaurants Entity

```json
{
   "restaurantId" : "STRING",
   "name" : "STRING",
   "img" : "STRING",
   "address" : "STRING",
   "latitude" : "DOUBLE",
   "longitude" : "DOUBLE",
   "tags" : "[STRING]",
   "timeTable" : [{ 
       "openingDays" : "[STRING]",
       "pairHours" : {
               "openingHour" : "INTEGER",
               "openingMinute" : "INTEGER",
               "closingHour" : "INTEGER", 
               "closingMinute" : "INTEGER"
      }}],
   "dishes" : [{
    "dishId" : "STRING",
    "name": "STRING",
    "description": "STRING",
    "baseMembership" : "INTEGER",
    "baseMembershipName" : "STRING",
    "stars" : "FLOAT",
    "hoursToCancel": "INTEGER"
}],
   "stars" : "FLOAT"
}
```

### 1. How to create a new restaurant?

* You must [register a new restaurant](https://github.com/yamilacasarini/restopassServer/wiki/API-Restaurants#1-register-new-restaurant). All fields on the request are mandatory, including dishes, but for your convenience it could be done in the next step. 
* Then, you must [add dishes](https://github.com/yamilacasarini/restopassServer/wiki/API-Restaurants#2-add-dishes). 
* Finally, you must [create the restaurant config](https://github.com/yamilacasarini/restopassServer/wiki/API-Restaurants#10-generate-slots-available-for-making-reservations-on-a-restaurant) in order to make it available for reservations. 

### 1. Register new restaurant.  

```
POST /restaurants
```

##### Request

```json
{
   "name" : "STRING",
   "img" : "STRING",
   "address" : "STRING",
   "latitude" : "DOUBLE",
   "longitude" : "DOUBLE",
   "tags" : "[STRING]",
   "hoursToCancel":"INTEGER",
   "timeTable" : [{ 
       "openingDays" : "[STRING]",
       "pairHours" : {
               "openingHour" : "INTEGER",
               "openingMinute" : "INTEGER",
               "closingHour" : "INTEGER", 
               "closingMinute" : "INTEGER"
      }}]
}
```

**Note:** The field openingDays accept some of MONDAY,TUESDAY,WEDNESDAY,THURSDAY,FRIDAY,SATURDAY,SUNDAY.

##### Response: **200 OK**

### 2. Add dishes

```
PATCH restaurants/dishes/{restaurantId}
```

##### Request

```json
{
    "name": "STRING",
    "description": "STRING",
    "baseMembership" : "STRING",
    "img" : "STRING"
}
```
**Note:** All fields are MANDATORY.
**Note:** The field topMembership accept one of BASIC,GOLD,PLATINUM


##### Response: **200 OK**

### 3. Get restaurant inside a Radius

!!!DEPRECATED - MUST USE [Restaurants by tag endpoint](https://github.com/yamilacasarini/restopassServer/wiki/API-Restaurants#4-get-restaurant-by-tags)

```
GET restaurants/{lat}/{lng}
```

##### Response: 

```json
["RESTAURANT"]
```

### 4. Get restaurant by Tags

```
GET restaurants/
```

##### Request:

```json
{
    "lat" : "DOUBLE",
    "lng" : "DOUBLE",
    "freeText": "STRING",
    "tags": ["STRING"],
    "topMembership": "INTEGER"
}
```

**Note:** The field _freeText_, _tags_ and _topMembership_ are optional. Fields _lat_ and _lng_ are MANDATORY.

##### Response: 

```json
["RESTAURANT"]
```

### 5. Get filter tags

```
GET restaurants/tags
```

##### Response: 

```json
{
   "memberships" : ["MEMBERSHIP"],
   "tags" : "Map(STRING,[STRING])"
}
```

**Note:** The field _tags_ is a Map of the titles of tags and the list of them as string.

### 6. Get restaurant by id

```
GET restaurants/{restaurantId}
```

##### Response: 

```json
{
"RESTAURANT"
}
```

### 7. Get all restaurants favorites for an user

```
GET restaurants/favorites
```

##### Response: 

```json
["RESTAURANT"]
```

### 8. Score a restaurant and a Dish

```
POST restaurants/score
```

##### Request: 

```json
{
   "restaurantId" : "STRING",
   "dishId" : "STRING",
   "starsRestaurant" : "INTEGER",
   "starsDish" : "INTEGER"
}
```

##### Response: 200 OK 

### 9. Update timetable of a restaurant 

```
PATCH restaurants/timetable/{restaurantId}
```

##### Request: 

```json
{
   "timeTable" : [{ 
       "openingDays" : "[STRING]",
       "pairHours" : {
               "openingHour" : "INTEGER",
               "openingMinute" : "INTEGER",
               "closingHour" : "INTEGER", 
               "closingMinute" : "INTEGER"
      }}]
}
```

##### Response: 200 OK 


### 10. Generate slots available for making reservations on a restaurant

```
POST restaurants/config
```

##### Request: 

```json
{
  "restaurantId" : "STRING",
    "tablesPerShift" : "INTEGER",
    "minutesGap" : "INTEGER",
    "maxDiners" : "INTEGER"
}
```

##### Response: 200 OK 




