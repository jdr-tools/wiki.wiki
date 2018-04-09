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
  "docs" : "<documentation link>"
}
```

Where `<field>` is the name of the required field you didn't give and `<documentation link>` is the link to the specific documentation.

__Meaning :__ You have not given a mandatory parameter. See the parameters section for more details about the mandatory parameters.

__Solution :__ Provide a value for the missing parameter.

### Field value already used

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "<field>",
  "error" : "uniq",
  "docs" : "<documentation link>"
}
```

Where `<field>` is the name of the field with a value already existing in the database, and `<documentation link>` is the link to the specific documentation for the error.

__Meaning :__ You did give a value for a field that already exists for this field in the database.

__Solution :__ Provide another value for this field.

### Wrong format

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "<field>",
  "error" : "pattern",
  "docs" : "<documentation link>"
}
```

Where `<field>` is the name of the field with a wrong format, and `<documentation link>` is the link to the specific documentation for the error.

__Meaning :__ The field does not respect the regular expression it's meant to.

_Solution :__ Provide a value respecting the regular expression in the field.

### Minimum length

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "<field>",
  "error" : "minlength",
  "docs" : "<documentation link>"
}
```

Where `<field>` is the name of the field being too short, and `<documentation link>` is the link to the specific documentation for the error.

__Meaning :__ You gave a value to the field that is too short, this should be longer than the minimum length characters.

__Solution :__ Provide a longer value for the field.

## 404 errors

### Value not found

__Status :__ 404

__Body :__
```
{
  "status" : 404,
  "field" : "<field>",
  "error" : "unknown",
  "docs" : "<documentation link>"
}
```

Where `<field>` is the name of the field with a not found value, and `<documentation link>` is the link to the specific documentation for the error.

__Meaning :__ The value you provided for the field could not be found in the database.

__Solution :__ Check the spelling of the value you gave, or give another value for this field.