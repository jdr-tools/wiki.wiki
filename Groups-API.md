# Description

This service manages groups. Groups gathers several users to give them access to some routes on the API and grant them some rights on the frontend application. Groups are generally manage by administrating users.

__URL :__ `https://arkaan-gateway.herokuapp.com/groups`

# Creation of a group

## Parameters

| field name | field type | required | uniq |
|------------|------------|----------|------|
| slug       | string     | yes      | yes  |

## Example

### Request
```
POST /groups
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "slug" : "example_group"
}
```

### Response
```
Status : 201
JSON Body : {
  "message" : "created",
  "item" : {
    "id" : "<group ID>",
    "slug" : "example_group"
  }
}
```

## 400 errors

### Slug not given

__Field :__ `slug`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### Slug too short

__Field :__ `slug`

__Minlength :__ 4

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#minimum-length)

### Slug with wrong format

__Field :__ `slug`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#wrong-format)

### Slug already taken

__Field :__ `slug`

__Pattern :__ `/\A[a-z]+(_[a-z]+)*\z/`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#field-value-already-used)

# Getting groups list

## Example

### Request

### Response

# Getting group informations

## Example

### Request

### Response

## 404 errors

### Group ID not found

__Field :__ `group_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# Getting group rights

## Example

### Request

### Response

## 404 errors

### Group ID not found

__Field :__ `group_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# Getting group routes

## Example

### Request

### Response

## 404 errors

### Group ID not found

__Field :__ `group_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# Deletion of a group

## Example

### Request

### Response

## 404 errors

### Group ID not found

__Field :__ `group_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)