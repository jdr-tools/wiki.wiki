# Common errors

These errors are common to every request made on the gateway used to access the services. If you make a request on the API, you could encounter any of these ones.

## 400 errors

### Application key not given

__Field :__ `app_key`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### Session ID not given

__Field :__ `app_key`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### Inactive service

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "service",
  "error" : "inactive",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/gateway-errors#inactive-service"
}
```

__Meaning :__ The service you're trying to make a request on has been marked inactive, and therefore cannot be reached right now.

__Solution :__ Contact us for more informations on the problem, or wait a short amount of time before issuing again the same request.

### Inactive route

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "service",
  "error" : "inactive",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/gateway-errors#inactive-route"
}
```

__Meaning :__ The route you're trying to make a request on has been marked inactive, and therefore cannot be reached right now.

__Solution :__ Contact us for more informations on the problem, or wait a short amount of time before issuing again the same request.

### No instance available

## 403 errors

### Application not premium

### Unauthorized session

## 404 errors

### Application key not found

__Field :__ `app_key`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

### Session ID not found

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)