# Description

This service manages the categories of rights. A category of right is a convenient way to gather several right.

__URL :__ `https://arkaan-gateway.herokuapp.com/categories`

# Creation of a category

## Example

### Request

### Response

## 400 errors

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