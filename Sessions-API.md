# Description

This API is used to manage the sessions of an account. A session is an object holding informations about the connection of a given user account on a given device.

__URL :__ `https://arkaan-sessions.herokuapp.com/`  
__Mapping :__ All routes are mapped on the `/sessions` route.  
__Note :__ All the routes on this service are premium, and can only be used by premium applications.

# Creation of a session

## 403 errors (Forbidden)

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

## 404 errors (Not Found)

### Account not found

__Status :__ 404,

__Body :__
```
{
  "status" : 404,
  "field" : "username",
  "error" : "unknown",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Sessions-API#account-not-found"
}
```

__Meaning :__ The value you provided in the `username` field could not be linked to an existing account.

__Solution :__ Check the spelling of the username you sent.

# Getting a session

## 404 errors (Not Found)

### Session not found

__Status :__ 404,

__Body :__
```
{
  "status" : 404,
  "field" : "session_id",
  "error" : "unknown",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Sessions-API#session-not-found"
}
```

__Meaning :__ The value you provided in the url for the session identifier could not be linked to an existing session.

__Solution :__ Check the spelling of the session ID you sent.

# Deleting a session

## 404 errors (Not Found)

### Session not found

__Status :__ 404,

__Body :__
```
{
  "status" : 404,
  "field" : "session_id",
  "error" : "unknown",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Sessions-API#session-not-found"
}
```

__Meaning :__ The value you provided in the url for the session identifier could not be linked to an existing session.

__Solution :__ Check the spelling of the session ID you sent.