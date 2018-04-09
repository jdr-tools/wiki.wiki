# Description

This API is used to manage the accounts (getting informations, update, create).

__URL :__ `https://arkaan-gateway.herokuapp.com/accounts`

1. [Creation of an account](https://github.com/jdr-tools/wiki/wiki/Accounts-API#creation-of-an-account)
2. [Obtaining account informations](https://github.com/jdr-tools/wiki/wiki/Accounts-API#obtaining-account-informations)
2. [Obtaining own account informations](https://github.com/jdr-tools/wiki/wiki/Accounts-API#obtaining-own-account-informations)
4. [Update of own account](https://github.com/jdr-tools/wiki/wiki/Accounts-API#update-of-own-account)

# Creation of an account

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Accounts-API#parameters)
2. [Example](https://github.com/jdr-tools/wiki/wiki/Accounts-API#example)
3. [400 errors](https://github.com/jdr-tools/wiki/wiki/Accounts-API#400-errors)

## Parameters

| field name            | field type            | required | uniq |
|-----------------------|-----------------------|----------|------|
| username              | string                | yes      | yes  |
| email                 | string                | yes      | yes  |
| password              | string                | yes      | no   |
| password_confirmation | string                | yes      | no   |
| lastname              | string                | no       | no   |
| firstname             | string                | no       | no   |
| birthdate             | ISO-8601 UTC datetime | no       | no   |

__Notes :__
- Emails must respect the regular expression `/\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/`
- Password confirmation must be identical to password

## Example

### Request
```
POST /accounts
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "username" : "Babausse"
  "password" : "fakepassword",
  "password_confirmation" : "fakepassword",
  "email" : "courtois.vincent@outlook.com",
  "firstname" : "Vincent",
  "lastname" : "Courtois",
  "birthdate" : "1989-08-29T21:50:00+00:00"
}
```

### Response
```
Status : 201
JSON Body : {
  "message": "created",
  "account": {
    "username" : "Babausse"
    "email" : "courtois.vincent@outlook.com",
    "firstname" : "Vincent",
    "lastname" : "Courtois",
    "birthdate" : "1989-08-29T21:50:00+00:00"
    "rights": []
  }
}
```

## 400 errors

1. [Missing parameter error](https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-parameter-error)
2. [Email already used](https://github.com/jdr-tools/wiki/wiki/Accounts-API#email-already-used)
3. [Email with a wrong format](https://github.com/jdr-tools/wiki/wiki/Accounts-API#password-confirmation-not-matching)
4. [Username already used](https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-already-used)
5. [Username too short](https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-too-short)

### Missing parameter error

__Status :__ 400

__Body :__ 
```
{
  "status" : 400,
  "field" : "<field>",
  "error" : "required",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-parameter-error"
}
```

where `<field>` can either be :
- `username`
- `password`
- `password_confirmation`
- `email`

__Meaning :__ You have not given a mandatory parameter. See the parameters section for more details about the mandatory parameters.

__Solution :__ Provide a value for the missing parameter.

### Email already used

__Status :__ 400
 
__Body :__
```
{
  "status" : 400,
  "field" : "email",
  "error" : "uniq",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#email-already-used"
}
```

__Meaning :__ The email is already used in our database.

__Solution :__ Provide another email in the dedicated field.

### Email with a wrong format

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "email",
  "error" : "pattern",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#email-with-a-wrong-format"
}
```

__Meaning :__ The email is given in a wrong format.

__Format :__ `/\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/`

__Solution :__ Change the value given in the `email` field for one with the correct format, or contact us if you're giving a valid email address, but not corresponding to the given format.

### Password confirmation not matching

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "password_confirmation",
  "error" : "confirmation",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#password-confirmation-not-matching"
}
```

__Meaning :__ The `password_confirmation` field doesn't match the `password` field

__Solution :__ Provide identical values for the `password` and `password_confirmation` fields

### Username already used

__Status :__ 400
__Body :__
```
{
  "status" : 400,
  "field" : "username",
  "error" : "uniq",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-already-used"
}
```
__Meaning :__ The username is already used in our database.

__Solution :__ Provide another username in the dedicated field.

### Username too short

__Status :__ 400
__Body :__
```
{
  "status" : 400,
  "field" : "username",
  "error" : "minlength",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-too-short"
}
```
__Meaning :__ You gave a username chorter than 6 characters.

__Solution :__ Provide a longer username in the dedicated field.

[Back to top](https://github.com/jdr-tools/wiki/wiki/Accounts-API)

# Obtaining account informations

1. [Example](https://github.com/jdr-tools/wiki/wiki/Accounts-API#example-1)
2. [404 errors](https://github.com/jdr-tools/wiki/wiki/Accounts-API#404-errors)

## Example

### Request
```
GET /accounts/<account ID>
Headers : {
  "Content-Type" : "application/json"
}
```

### Response

```
Status : 200
JSON Body : {
  "account": {
    "username": "Babausse",
    "lastname": "Courtois",
    "firstname": "Vincent",
    "email": "courtois.vincent@outlook.com",
    "birthdate": "1989-08-29T21:50:00+00:00",
    "rights": []
  }
}
```

## 404 errors

### Account ID not found

__Status :__ 404

__Body :__
```
{
  "status" : 404,
  "field" : "account_id",
  "error" : "unknown",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#account-id-not-found"
}
```
__Meaning :__ You provided a unique identifier as URL parameter that does not belong to any account in the database.

__Solution :__ Check the spelling of the account identifier you gave as route parameter.

[Back to top](https://github.com/jdr-tools/wiki/wiki/Accounts-API)

# Obtaining own account informations

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Accounts-API#parameters-1)
2. [Example](https://github.com/jdr-tools/wiki/wiki/Accounts-API#example-2)
3. [404 errors](https://github.com/jdr-tools/wiki/wiki/Accounts-API#404-errors-1)

## Parameters

| field name | field type | required | uniq |
|------------|------------|----------|------|
| session_id | string     | yes      | -    |

## Example

### Request
```
GET /accounts/own
Headers : {
  "Content-Type" : "application/json"
}
```

### Response

```
Status : 200
JSON Body : {
  "account": {
    "username": "Babausse",
    "lastname": "Courtois",
    "firstname": "Vincent",
    "email": "courtois.vincent@outlook.com",
    "birthdate": "1989-08-29T21:50:00+00:00",
    "rights": []
  }
}
```

## 404 errors

### session ID not found

__Status :__ 404

__Body :__
```
{
  "status" : 404,
  "field" : "session_id",
  "error" : "unknown",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#session-id-not-found"
}
```
__Meaning :__ You provided a unique identifier in the `session_id` that can't be linked to any session in the database.

__Solution :__ Check the spelling of the session identifier you gave as route parameter.

[Back to top](https://github.com/jdr-tools/wiki/wiki/Accounts-API)

# Update of own account

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Accounts-API#parameters-2)
2. [Example](https://github.com/jdr-tools/wiki/wiki/Accounts-API#example-3)
3. [400 errors](https://github.com/jdr-tools/wiki/wiki/Accounts-API#400-errors-1)
4. [404 errors](https://github.com/jdr-tools/wiki/wiki/Accounts-API#404-errors-2)

## Parameters

| field name            | field type            | required | uniq |
|-----------------------|-----------------------|----------|------|
| username              | string                | no       | yes  |
| email                 | string                | no       | yes  |
| password              | string                | maybe    | no   |
| password_confirmation | string                | no       | no   |
| firstname             | string                | no       | no   |
| lastname              | string                | no       | no   |
| birthdate             | ISO-8601 UTC datetime | no       | no   |

__Notes :__
- Emails must respect the regular expression `/\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/`
- Password confirmation must be identical to password
- Password confirmation is required only if the password is given to be changed.

## Example

### Request
```
PUT /accounts/<account ID>
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "username" : "Babaussine"
  "firstname" : "Vince",
}
```

### Response

```
Status : 200
JSON Body : {
  "message": "updated",
  "account": {
    "username" : "Babaussine"
    "email" : "courtois.vincent@outlook.com",
    "firstname" : "Vince",
    "lastname" : "Courtois",
    "birthdate" : "1989-08-29T21:50:00+00:00"
    "rights": []
  }
}
```

## 400 errors

1. [Missing password confirmation error](https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-password-confirmation-error)
2. [Email already used](https://github.com/jdr-tools/wiki/wiki/Accounts-API#email-already-used-1)
3. [Email with a wrong format](https://github.com/jdr-tools/wiki/wiki/Accounts-API#email-with-a-wrong-format-1)
4. [Password confirmation not matching](https://github.com/jdr-tools/wiki/wiki/Accounts-API#password-confirmation-not-matching-1)
5. [Username already used](https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-already-used-1)
6. [Username too short](https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-too-short-1)

### Missing password confirmation error

__Status :__ 400

__Body :__ 
```
{
  "status" : 400,
  "field" : "password_confirmation",
  "error" : "required",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-password-confirmation-error"
}
```

__Meaning :__ You have not given the password confirmation when giving the password to change it.

__Solution :__ Provide a value for the password confirmation if you want to change the password.

### Email already used

__Status :__ 400
 
__Body :__
```
{
  "status" : 400,
  "field" : "email",
  "error" : "uniq",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#email-already-used-1"
}
```

__Meaning :__ The email is already used in our database.

__Solution :__ Provide another email in the dedicated field.

### Email with a wrong format

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "email",
  "error" : "pattern",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#email-with-a-wrong-format-1"
}
```

__Meaning :__ The email is given in a wrong format.

__Format :__ `/\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/`

__Solution :__ Change the value given in the `email` field for one with the correct format, or contact us if you're giving a valid email address, but not corresponding to the given format.

### Password confirmation not matching

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "password_confirmation",
  "error" : "confirmation",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#password-confirmation-not-matching-1"
}
```

__Meaning :__ The `password_confirmation` field doesn't match the `password` field

__Solution :__ Provide identical values for the `password` and `password_confirmation` fields

### Username already used

__Status :__ 400
__Body :__
```
{
  "status" : 400,
  "field" : "username",
  "error" : "uniq",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-already-used-1"
}
```
__Meaning :__ The username is already used in our database.

__Solution :__ Provide another username in the dedicated field.

### Username too short

__Status :__ 400
__Body :__
```
{
  "status" : 400,
  "field" : "username",
  "error" : "minlength",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-too-short-1"
}
```
__Meaning :__ You gave a username chorter than 6 characters.

__Solution :__ Provide a longer username in the dedicated field.

## 404 errors

### Session not found

__Status :__ 404

__Body :__
```
{
  "status" : 404,
  "field" : "session_id",
  "error" : "unknown",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#session-not-found"
}
```

__Meaning :__ The value provided in the `session_id` field could not be linked to any session in the database.

__Solution :__ check the spelling of the session ID you're sending.

[Back to top](https://github.com/jdr-tools/wiki/wiki/Accounts-API)