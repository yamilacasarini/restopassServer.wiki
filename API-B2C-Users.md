B2C Employer User entity

```json
{
    "companyId": "STRING",
    "companyName": "STRING",
    "percentageDiscountPerMembership": ["FLOAT"],
    "employeeEmails": ["STRING"]
}
```

B2C Employee User entity

```json
{
    "companyName": "STRING",
    "percentageDiscountPerMembership": ["FLOAT"]
}
```


### 1. How to create a new B2C User Employee?

* User's email must be included in _employeeEmails_ field in their Employer User. It could be added at any time, server will check if user exists and update state if necessary.
* If Employer User is created AFTER Employee User creation, the server will update their state. 
* If Employer User is created BEFORE Employee User creation, the employee will be created as B2CUser. 

### 1. Register new employer

```
POST /users/b2c
```

##### Request

```json
{
"B2C Employer User entity"
}
```

**Note:** All fields are MANDATORY. Company Name is UNIQUE.

##### Response: **200 OK**

### 2. Update list of discounts for a company

```
PATCH /users/b2c
```

##### Request

```json
{
   "companyId": "STRING",
   "percentageDiscountPerMembership": ["FLOAT"],
}
```

**Note:** All fields are MANDATORY.

##### Response: **200 OK**

