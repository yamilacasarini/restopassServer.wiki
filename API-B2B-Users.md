B2B Employer User entity

```json
{
    "companyId": "STRING",
    "companyName": "STRING",
    "percentageDiscountPerMembership": ["FLOAT"],
    "employeesEmails": ["STRING"]
}
```

B2B Employee User entity

```json
{
    "companyName": "STRING",
    "percentageDiscountPerMembership": ["FLOAT"]
}
```


### 1. How to create a new B2B User Employee?

* User's email must be included in _employeeEmails_ field in their Employer User. It could be added at any time, server will check if user exists and update state if necessary.
* If Employer User is created AFTER Employee User creation, the server will update their state. 
* If Employer User is created BEFORE Employee User creation, the employee will be created as B2BUser. 

### 1. Register new employer

```
POST /users/b2b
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
PATCH /users/b2b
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

