# Description

This service manages the rights (creation and deletion). Rights can usually only be modified by administrator of the application, they symbolize the access to feature in the frontend-side of the application (the backend being administrated by access to the routes itself).

__URL :__ `https://arkaan-gateway.herokuapp.com/rights`

1. [Creation of a right](https://github.com/jdr-tools/wiki/wiki/Rights-API#creation-of-a-right)
2. [Deletion of a right](https://github.com/jdr-tools/wiki/wiki/Rights-API#deletion-of-a-right)

# 1. Creation of an right

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Rights-API#parameters)
2. [Example](https://github.com/jdr-tools/wiki/wiki/Rights-API#example)
3. [400 errors](https://github.com/jdr-tools/wiki/wiki/Rights-API#400-errors)
4. [404 errors](https://github.com/jdr-tools/wiki/wiki/Rights-API#404-errors)

## 1.1. Parameters

| field name  | field type | required | uniq |
|-------------|------------|----------|------|
| slug        | string     | yes      | yes  |
| category_id | string     | yes      | yes  |

## 1.2. Example

### 1.2.1. Request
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

### 1.2.2. Response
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

## 1.3. 400 errors

### 1.3.1. Slug not given

__Field :__ `slug`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### 1.3.2. Category ID not given

__Field :__ `category_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### 1.3.3. Slug too short

__Field :__ `slug`

__Minlength :__ 4

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#minimum-length)

### 1.3.4. Slug with wrong format

__Field :__ `slug`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#wrong-format)

### 1.3.5. Slug already taken

__Field :__ `slug`

__Pattern :__ `/\A[a-z]+(_[a-z]+)*\z/`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#field-value-already-used)

## 1.4. 404 errors

### 1.4.1. Category not found

__Field :__ `category_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Sessions-API)

# 2. Deletion of a right

1. [Example](https://github.com/jdr-tools/wiki/wiki/Rights-API#example-1)
2. [404 errors](https://github.com/jdr-tools/wiki/wiki/Rights-API#404-errors-1)

## 2.1. Example

### 2.1.1. Request
```
DELETE /rights/<right ID>
Headers : {
  "Content-Type" : "application/json"
}
```

### 2.1.2. Response
```
Status : 200
JSON Body : {
  "message" : "deleted"
}
```

## 2.2. 404 errors

### 2.2.1. Right ID not found

__Field :__ `right_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Sessions-API)