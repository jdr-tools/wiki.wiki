# Description

# Creation of a campaign

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#parameters)
1. [Example](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#example)
1. [400 errors](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#400-errors)

## Parameters

| field name  | field type       | required | uniq | default |
|-------------|------------------|----------|------|---------|
| title       | string           | yes      | yes  | -       |
| description | string           | no       | no   | -       |
| is_private  | boolean          | no       | no   | true    |
| tags        | array of strings | no       | no   | [ ]     |

## Example

### Request

### Response

## 400 errors

# Getting campaigns list

## Example

### Request

### Response

# Getting a campaign

## Example

### Request

### Response

## 404 errors

# Getting campaign invitations

## Example

### Request

### Response

## 404 errors

### campaign ID not found

# Update of a campaign

## Parameters

## Example

### Request

### Response

## 400 errors

## 404 errors

### campaign ID not found

# Deletion of a campaign

## Example

### Request

### Response

## 404 errors

### campaign ID not found