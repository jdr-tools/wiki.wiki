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
```
GET /groups
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200
JSON Body : {
  "count" : 1,
  "items" : [
    {
      "id" : "<group ID>",
      "slug" : "example_group"
    }
  ]
}
```

# Getting group informations

## Example

### Request
```
GET /groups/<group ID>
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200
JSON Body : {
  "id" : "<group ID>",
  "slug" : "example_group"
}
```

## 404 errors

### Group ID not found

__Field :__ `group_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# updating group rights

## Parameters

| field name | field type       | required | uniq |
|------------|------------------|----------|------|
| rights     | array of strings | no       | no   |

## Example

### Request
```
PATCH /groups/<group ID>
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "rights" : ["<right ID>"]
}
```

### Response
```
Status : 200
JSON Body : {
  "message" : "updated",
  "item" : {
    "id" : "<group ID>",
    "slug" : "example_group",
    "rights" : [
      {
        "id" : "<right ID">
        "slug" : "example_right"
      }
    ]
  }
}
```

## 404 errors

### Group ID not found

__Field :__ `group_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

### Right ID not found

__Note :__ This error can apply to any right ID given in the parameter's value. The ID in error can be found in the `data` field of the response.

__Field :__ `right_id` (any value of the array)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# updating group routes

## Parameters

| field name | field type       | required | uniq |
|------------|------------------|----------|------|
| routes     | array of strings | no       | no   |

## Example

### Request
```
PATCH /groups/<group ID>/routes
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "routes" : ["<route ID>"]
}
```

### Response
```
Status : 200
JSON Body : {
  "message" : "updated",
  "item" : {
    "id" : "<group ID>",
    "slug" : "example_group",
    "routes" : [
      {
        "id" : "<route ID">
        "verb" : "patch",
        "path" : "/groups/:id/routes"
      }
    ]
  }
}
```

## 404 errors

### Group ID not found

__Field :__ `group_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

### Route ID not found

__Note :__ This error can apply to any route ID given in the parameter's value. The ID in error can be found in the `data` field of the response.

__Field :__ `route_id` (any value of the array)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# Deletion of a group

## Example

### Request
```
DELETE /<group ID>
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200
JSON Body : {
  "message" : "deleted"
}
```

## 404 errors

### Group ID not found

__Field :__ `group_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)