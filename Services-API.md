# Description

This service manages the services. A service is one of our applications.

__URL :__ `https://arkaan-gateway.herokuapp.com/services`

# Getting services list

## Example

### Request
```
GET /services
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200,
JSON Body : {
  "count" : 1,
  "items" : {
    "path" : "https://arkaan-services.herokuapp.com/",
    "key" : "services",
    "id" : "<service ID>",
    "routes" : [
      {
        "id" : "<route ID>",
        "path" : "/",
        "verb" : "get"
      }
    ]
  }
}
```