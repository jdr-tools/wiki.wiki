# Description

This API is used to manage the sessions of an account. A session is an object holding informations about the connection of a given user account on a given device.

__URL :__ `https://arkaan-gateway.herokuapp.com/sessions`

__Note :__ All the routes on this service are premium, and can only be used by premium applications.

1. [Creation of a session](https://github.com/jdr-tools/wiki/wiki/Sessions-API#creation-of-a-session)
2. [Getting a session](https://github.com/jdr-tools/wiki/wiki/Sessions-API#getting-a-session)
3. [Deleting a session](https://github.com/jdr-tools/wiki/wiki/Sessions-API#deleting-a-session)

# Creation of a session

1. [Example](https://github.com/jdr-tools/wiki/wiki/Sessions-API#example)
2. [403 errors](https://github.com/jdr-tools/wiki/wiki/Sessions-API#403-errors)
3. [404 errors](https://github.com/jdr-tools/wiki/wiki/Sessions-API#404-errors)

## Parameters

## Example

### Request

```
POST /sessions
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "username": "<valid username>",
  "password" : "<right password>"
}
```

### Response

```
Status : 201,
JSON Body : {
  "account_id" : "<account ID>",
  "created_at" : "<Date of creation>",
  "token" : "<session token>"
}
```

- The account ID is the one of the account creating the session.
- The date of creation is an UTC date formatted as an ISO-8601 date.
- The token is unique for this session and will be used in other requests.

## 400 errors

### Username not given

### Password not given

## 403 errors

### Password not matching

__Status :__ `403` (`Forbidden`)

__Body :__
```
{
  "status" : 403,
  "field" : "password",
  "error" : "wrong",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Sessions-API#password-not-matching"
```

__Meaning :__ the string you provided in the `password` field seem to not be the same than the password associated to the user with the username provided in the `username` field.

__Solution :__ Prompt the user to enter another password and make a new request.

## 404 errors

### Account not found

__Field :__ `account_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Sessions-API)

# Getting a session

1. [Example](https://github.com/jdr-tools/wiki/wiki/Sessions-API#example-1)
2. [404 errors](https://github.com/jdr-tools/wiki/wiki/Sessions-API#404-errors-not-found-1)

## Example

### Request
```
GET /sessions/<valid session ID>
Headers: {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200
JSON Body : {
  "account_id" : "<account ID>"
  "created_at" : "<creation date>",
  "token" : "<session token>"
}
```

## 404 errors (Not Found)

### Session not found

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Sessions-API)

# Deleting a session

1. [Example](https://github.com/jdr-tools/wiki/wiki/Sessions-API#example-2)
2. [404 errors](https://github.com/jdr-tools/wiki/wiki/Sessions-API#404-errors-not-found-2)

## Example

### Request
```
DELETE /sessions/<valid session ID>
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200,
JSON Body : {
  "message" : "deleted"
}
```

## 404 errors (Not Found)

### Session not found

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Sessions-API)