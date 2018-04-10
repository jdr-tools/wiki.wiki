# Description

This service manages the categories of rights. A category of right is a convenient way to gather several right.

__URL :__ `https://arkaan-gateway.herokuapp.com/categories`

# Creation of a category

## Example

### Request
```
POST /categories
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "slug" : "example_category"
}
```

### Response
```
Status 201
JSON Body : {
  "message" : "created"
  "id" : "<category ID>",
  "slug" : "example_category"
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

[Back to top](https://github.com/jdr-tools/wiki/wiki/Categories-API)

# Getting a category

## Example

### Request
```
GET /categories/<category ID>
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200
JSON Body : {
  "id" : "<category ID>",
  "slug" : "example_category",
  "count" : "1",
  "rights" : [
    "id" : "<right ID>",
    "slug" : "example_right",
    "groups" : 0
  ]
}
```

## 404 errors

### Category ID not found

__Field :__ `category_id` in the URL

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Categories-API)

# Deletion of a category

## Example

### Request
```
DELETE /categories/<category ID>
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

__Field :__ `category_id` in the URL

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Categories-API)