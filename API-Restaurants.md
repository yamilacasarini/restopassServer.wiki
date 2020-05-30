### 1. Register new restaurant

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
   "timeTable" : [{ 
       "openingDays" : "[STRING]",
       "openingHour" : "STRING",
       "closingHour" : "STRING"
     }]
}
```

**Note:** The field openingDays accept some of MONDAY,TUESDAY,WEDNESDAY,THURSDAY,FRIDAY,SATURDAY,SUNDAY.

##### Response: **200 OK**

### 2. Add dishes

```
POST restaurants/dishes/{restaurantId}
```

##### Request

```json
{
    "name": "STRING",
    "description": "STRING",
    "topMembership" : "STRING"
}
```
**Note:** The field topMembership accept one of BASIC,GOLD,PLATINUM


##### Response: **200 OK**

### 3. Get restaurant inside a Radius

```
GET restaurants/{lat}/{lng}
```

##### Response: 

```json
[{
   "restaurantId" : "STRING",
   "name" : "STRING",
   "img" : "STRING",
   "address" : "STRING",
   "latitude" : "DOUBLE",
   "longitude" : "DOUBLE",
   "tags" : "[STRING]",
   "timeTable" : [{ 
       "openingDays" : "[STRING]",
       "openingHour" : "STRING",
       "closingHour" : "STRING"
     }],
   "dishes" : [{
    "name": "STRING",
    "description": "STRING",
    "topPlan" : "STRING",
    "stars" : "DOUBLE"
}],
   "stars" : "DOUBLE"
}]
```

### 4. Get restaurant by Tags

```
GET restaurants/
```

##### Request:

```json
{
    "freeText": "STRING",
    "tags": ["STRING"],
    "topMembership": "STRING"
}
```

##### Response: 

```json
[{
   "restaurantId" : "STRING",
   "name" : "STRING",
   "img" : "STRING",
   "address" : "STRING",
   "latitude" : "DOUBLE",
   "longitude" : "DOUBLE",
   "tags" : "[STRING]",
   "timeTable" : [{ 
       "openingDays" : "[STRING]",
       "openingHour" : "STRING",
       "closingHour" : "STRING"
     }],
   "dishes" : [{
    "name": "STRING",
    "description": "STRING",
    "topPlan" : "STRING",
    "stars" : "DOUBLE"
}],
   "stars" : "DOUBLE"
}]
```

### 5. Get filter tags

```
GET restaurants/tags
```

##### Response: 

```json
{
   "memberships" : ["STRING"],
   "tags" : "Map("STRING",["STRING"])"
}
```

**Note:** The field tags is a Map of the titles of tags and the list of them as string.

