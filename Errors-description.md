# Errors description

This page aaims at describing the common behaviours for some case of errors. You'll be redirect from each specific error to here to have more informations.

## 400 errors

### Missing parameter

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "<field>",
  "error" : "required",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Accounts-API#missing-parameter-error"
}
```

Where `<field>` is the name of the required field you didn't give.

__Meaning :__ You have not given a mandatory parameter. See the parameters section for more details about the mandatory parameters.

__Solution :__ Provide a value for the missing parameter.