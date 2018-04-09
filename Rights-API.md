# Description

This service manages the rights (creation and deletion). It's a premium-only service, meaning that only premium applications can access it.

__URL :__ `https://arkaan-gateway.herokuapp.com/rights`

1. [Creation of a right](https://github.com/jdr-tools/wiki/wiki/Rights-API#creation-of-a-right)

# Creation of an account

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Rights-API#parameters)

## Parameters

| field name  | field type | required | uniq |
|-------------|------------|----------|------|
| slug        | string     | yes      | yes  |
| category_id | string     | yes      | yes  |

