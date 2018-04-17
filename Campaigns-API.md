# Description

This service is among the most important ones and manages anything regarding campaign. A campaign is a set of games you play between friends on the same subject, and usually the same game.

__URL :__ `https://arkaan-gateway.herokuapp.com/campaigns`

1. [Creation of a campaign](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#creation-of-a-campaign)
2. [Getting campaigns list](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#getting-campaigns-list)
3. [Getting a campaign](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#getting-a-campaign)
4. [Getting campaign invitations](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#getting-campaign-invitations)
5. [Update of a campaign](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#update-of-a-campaign)
6. [Deletion of a campaign](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#deletion-of-a-campaign)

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
| session_id  | string           | yes      | no   | -       |

## Example

### Request
```
POST /campaigns
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "title" : "My superb title",
  "description" : "A longer description",
  "is_private" : true,
  "tags" : ["first_tag", "second tag"],
  "session_id" : "<session ID>"
}
```

### Response
```
Status : 201
JSON Body : {
  "message" : "created",
  "item" : {
    "id" : "<campaign ID>",
    "title" : "My superb title",
    "description" : "A longer description",
    "is_private" : true,
    "tags" : ["first_tag", "second tag"],
    "creator" : {
      "id" : "<my account ID>",
      "username" : "Babausse",
    }
  }
}
```

## 400 errors

### Title not given

__Field :__ `title`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### Title too short

__Field :__ `title`

__Minlength :__ 4

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#minimum-length)

### Title not uniq for this user

__Field :__ `title`

__Note :__ The unicity is needed for each user, two users can create two campaigns with the same name.

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#field-value-already-used)

### Session ID not given

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

## 404 errors

### Session ID not found

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# Getting campaigns list

## Example

### Request
```
GET /campaigns
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status 200
JSON Body : {
  "count" : 1,
  "items" : [
    {
      "id" : "<campaign ID>",
      "title" : "My superb title",
      "description" : "A longer description",
      "is_private" : true,
      "tags" : ["first_tag", "second tag"],
      "creator" : {
        "id" : "<my account ID>",
        "username" : "Babausse",
      }
    }
  ]
}
```

# Getting a campaign

__Verb :__ `GET`

__URL :__ `/:id`

This route is used to obtain informations about a specific campaign. To be authorized to access informations about a campaign, you need to respect one of the following criteria :
- The campaign is public (his `is_private` flag is set to false)
- You are the creator of the campaign
- You have an invitation not yet accepted in this campaign (`accepted` is false in the invitation)
- You have an accepted invitation in the campaign (`accepted` is true)

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#parameters-1)
2. [400 errors](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#400-errors-1)
3. [403 errors](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#403-errors)
4. [404 errors](https://github.com/jdr-tools/wiki/wiki/Campaigns-API#404-errors-1)

## Parameters

| field name | field type | required |
|------------|------------|----------|
| session_id | string     | yes      |

## Example

### Request
```
GET /campaigns/<campaign_id>
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200
JSON Body : {
  "id" : "<campaign ID>",
  "title" : "My superb title",
  "description" : "A longer description",
  "is_private" : true,
  "tags" : ["first_tag", "second tag"],
  "creator" : {
    "id" : "<my account ID>",
    "username" : "Babausse",
  }
}
```

## 400 errors

### Session not found

## 403 errors

### Session not authorized

## 404 errors

### campaign ID not found

__Field :__ `campaign_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# Getting campaign invitations

## Example

### Request
```
GET /campaigns/<campaign_id>/invitations
Headers : {
  "Content-Type" : "application/json"
}
```

### Response
```
Status : 200
JSON Body : {
  "accepted" : {
    "count" : 1,
    "items" : [
      {
        "id" : "<accepted invitation ID>",
        "creator" : "Babausse",
        "username" : "Drazhel"
      }
    ]
  },
  "pending" : {
    "count" : 1,
    "items" : [
      {
        "id" : "<pendinginvitation ID>",
        "creator" : "Babausse",
        "username" : "Dimeone"
      }
    ]
  }
}
```

## 404 errors

### campaign ID not found

__Field :__ `campaign_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# Update of a campaign

## Parameters

| field name  | field type       | required | uniq |
|-------------|------------------|----------|------|
| title       | string           | no       | yes  |
| description | string           | no       | no   |
| is_private  | boolean          | no       | no   |
| tags        | array of strings | no       | no   |

## Example

### Request

### Response

## 400 errors

### Title too short

__Field :__ `title`

__Minlength :__ 4

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#minimum-length)

### Title not uniq for this user

__Field :__ `title`

__Note :__ The unicity is needed for each user, two users can create two campaigns with the same name.

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#field-value-already-used)

## 404 errors

### campaign ID not found

__Field :__ `campaign_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

# Deletion of a campaign

## Example

### Request

### Response

## 404 errors

### campaign ID not found

__Field :__ `campaign_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)