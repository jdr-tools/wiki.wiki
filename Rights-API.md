# Description

This service manages the rights (creation and deletion). It's a premium-only service, meaning that only premium applications can access it.

__URL :__ `https://arkaan-gateway.herokuapp.com/rights`

1. [Creation of a right](https://github.com/jdr-tools/wiki/wiki/Rights-API#creation-of-a-right)

# Creation of an account

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Rights-API#parameters)
1. [Example](https://github.com/jdr-tools/wiki/wiki/Rights-API#example)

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