
**Note:** Every request with body must implement the Content-Type header with value "application/json".

**Note 2:** Every request that need authentication (will be marked as *secure action*) must implement the X-Auth-Token header, providing the user token to validate him. 

**Note 3:** In case none X-Auth-Token header is provide, userId header could be send with user's email. ONLY FOR TESTS.

#### Exceptions

All exceptions in this API responses to the following model: 

```json
{
    "code": "INTEGER",
    "httpStatusCode": "INTEGER",
    "message": "STRING"
}
```

Example: 

```json
{
    "code": 40001,
    "httpStatusCode": 400,
    "message": "Invalid username or pass"
}
```





