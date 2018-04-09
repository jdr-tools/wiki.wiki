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

1. [Missing username](https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-username)
2. [Missing email](https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-email)
3. [Missing password](https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-password)
4. [Missing password confirmation](https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-password-confirmation)
5. [Email already used](https://github.com/jdr-tools/wiki/wiki/Accounts-API#email-already-used)
6. [Email with a wrong format](https://github.com/jdr-tools/wiki/wiki/Accounts-API#password-confirmation-not-matching)
7. [Username already used](https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-already-used)
8. [Username too short](https://github.com/jdr-tools/wiki/wiki/Accounts-API#username-too-short)

### Missing username

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

__Field :__ `username`

### Missing email

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

__Field :__ `email`

### Missing password

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

__Field :__ `password`

### Missing password confirmation

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

__Field :__ `password_confirmation`

### Email already used

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#field-value-already-used)

__Field :__ `email`

### Email with a wrong format

__Field :__ 400

__Regex :__ `/\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#wrong-format)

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

__Field :__ `username`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#field-value-already-used`)

### Username too short

__Field :__ `username`

__Minlength :__ 6

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#minimum-length)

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

__Field :__ `account_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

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

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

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

__Field :__ `password_confirmation`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

__Note :__ This error only occurs if you provided a value for the `password` field.

### Email already used

__Field :__ `email`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#field-value-already-used)

### Email with a wrong format

__Field :__ `email`

__Regex :__ `/\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#wrong-format)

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

__Field :__ `username`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#field-value-already-used)

### Username too short

__Field :__ `username`

__Minlength :__ 6

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#minimum-length)

## 404 errors

### Session not found

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Accounts-API)