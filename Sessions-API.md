# Description

This API is used to manage the sessions of an account. A session is an object holding informations about the connection of a given user account on a given device.

__URL :__ `https://arkaan-sessions.herokuapp.com/`
__Mapping :__ All routes are mapped on the `/sessions` route.

# Creation of a session

## 403 errors (Forbidden)

### The given password doesn't match the password of the account

__Status :__ `403` (`Forbidden`)

__Body :__
```
{
  "status" : 403,
  "field" : "password",
  "
```