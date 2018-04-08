# Example

| field name            | field type            | required | uniq | minlength | pattern                                     | other                         |
|-----------------------|-----------------------|----------|------|-----------|---------------------------------------------|-------------------------------|
| username              | string                | yes      | yes  | 6         | -                                           | -                             |
| email                 | string                | yes      | yes  | -         | /\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/ | -                             |
| password              | string                | yes      | no   | -         | -                                           | -                             |
| password_confirmation | string                | yes      | no   | -         | -                                           | Must be identical to password |
| lastname              | string                | no       | no   | -         | -                                           | -                             |
| firstname             | string                | no       | no   | -         | -                                           | -                             |
| birthdate             | ISO-8601 UTC datetime | no       | no   | -         | -                                           | -                             |

## Request
```
POST /accounts
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "username" : "Babausse"
  "password" : "fakepassword",
  "password_confirmation" : "fakepassword",
  "email" : "fakemail@fake.com",
  "firstname" : "Vincent",
  "lastname" : "Courtois",
  "birthdate" : "1989-08-29T21:50:00+00:00"
}
```

## Response
```
Status : 201
JSON Body : {
  "message": "created",
  "account": {
    "username" : "Babausse"
    "email" : "fakemail@fake.com",
    "firstname" : "Vincent",
    "lastname" : "Courtois",
    "birthdate" : "1989-08-29T21:50:00+00:00"
    "rights": [(<right>)*]
  }
}
```

# Errors

### Bad Request (400) errors

#### Missing parameter error

__Status :__ 400  
__Body :__ `{"message": "missing.<parameter>"}` where `<parameter>` can either be `username`, `password`,  `password_confirmation` or `email`  
__Meaning :__ You have not given a mandatory parameter. See the parameters section for more details about the mandatory parameters.

### Unprocessable entity (422) errors

#### Email already used

__Status :__ 422  
__Body :__ `{"message": "account.email.uniq"}`  
__Meaning :__ The email is already used in our database.  
__Solution :__ Provide another email in the dedicated field.

### Email with a wrong format

__Status :__ 422  
__Body :__ `{"message": "account.email.format"}`  
__Meaning :__ The email is given in a wrong format.  
__Format :__ `/\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}\z/`  
__Solution :__ Change the value given in the `email` field for one with the correct format, or contact us if you're giving a valid email address, but not corresponding to the given format.

#### Password confirmation not matching

__Status :__ 422  
__Body :__ `{"message": "account.password.confirmation"}`  
__Meaning :__ The `password_confirmation` field doesn't match the `password` field  
__Solution :__ Provide identical values for the `password` and `password_confirmation` fields

#### Username already used

__Status :__ 422  
__Body :__ `{"message": "account.username.uniq"}`  
__Meaning :__ The username is already used in our database.  
__Solution :__ Provide another username in the dedicated field.

#### Username too short

__Status :__ 422  
__Body :__ `{"message": "account.username.too_short"}`  
__Meaning :__ You gave a username chorter than 6 characters.  
__Solution :__ Provide a longer username in the dedicated field.

#### Username not given