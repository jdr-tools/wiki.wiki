# Description

This service manages the rights (creation and deletion). Rights can usually only be modified by administrator of the application, they symbolize the access to feature in the frontend-side of the application (the backend being administrated by access to the routes itself).

__URL :__ `https://arkaan-gateway.herokuapp.com/rights`

1. [Creation of a right](https://github.com/jdr-tools/wiki/wiki/Rights-API#creation-of-a-right)
1. [Deletion of a right](https://github.com/jdr-tools/wiki/wiki/Rights-API#deletion-of-a-right)

# Creation of an right

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Rights-API#parameters)
2. [Example](https://github.com/jdr-tools/wiki/wiki/Rights-API#example)
3. [400 errors](https://github.com/jdr-tools/wiki/wiki/Rights-API#400-errors)
4. [404 errors](https://github.com/jdr-tools/wiki/wiki/Rights-API#404-errors)

## Parameters

| field name  | field type | required | uniq |
|-------------|------------|----------|------|
| slug        | string     | yes      | yes  |
| category_id | string     | yes      | yes  |

## Example

### Request
```
POST /rights
Headers : {
  "Content-Type": "application/json"
}
JSON Body : {
  "slug" : "valid_slug",
  "category_id" : "<account ID>"
}
```

### Response
```
Status : 201
JSON Body : {
  "message" : "created",
  "item" : {
    "id" : "<right ID>",
    "slug" : "valid_slug",
    "category" : {
      "id" : "<category ID>",
      "slug" : "category_slug",
    }
  }
}
```

## 400 errors

### Slug not given

__Field :__ `slug`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### Category ID not given

__Field :__ `category_id`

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

## 404 errors

### Category not found

__Field :__ `category_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Sessions-API)

# Deletion of a right

1. [Example](https://github.com/jdr-tools/wiki/wiki/Rights-API#example-1)
2. [404 errors](https://github.com/jdr-tools/wiki/wiki/Rights-API#404-errors-1)

## Example

### Request
```
DELETE /rights/<right ID>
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

### Right ID not found

__Field :__ `right_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Sessions-API)