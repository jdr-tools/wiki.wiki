# Description

An invitation is issued to a player, by a player, to join a campaign already created.

__URL :__ `https://arkaan-gateway.herokuapp.com/invitations`

1. [Creation of an invitation](https://github.com/jdr-tools/wiki/wiki/Invitations-API#creation-of-an-invitation)
2. [Update of an invitation](https://github.com/jdr-tools/wiki/wiki/Invitations-API#update-of-an-invitation)
3. [Deletion of an invitation](https://github.com/jdr-tools/wiki/wiki/Invitations-API#deletion-of-an-invitation)

# Creation of an invitation

1. [Parameters](https://github.com/jdr-tools/wiki/wiki/Invitations-API#parameters)
2. [Example](https://github.com/jdr-tools/wiki/wiki/Invitations-API#example)
3. [400 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#400-errors)
4. [403 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#403-errors)
5. [404 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#404-errors)

## Parameters

## Example

### Request

### Response

## 400 errors

### Session ID not given

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### Campaign ID not given

__Field :__ `campaign_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### Username not given

__Field :__ `username`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

### Invitation already pending

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "username",
  "error" : "already_pending",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Invitations-API#invitation-already-pending"
}
```

__Meaning :__ This username has already been invited in this campaign, and has not already accepted the invitation, therefore you can't spam him with new ones.

__Solution :__ If you're the account that created the previous invitation, delete it, else wait for the person you wanted to invite to accept or deny the previous one.

### Invitation already accepted

__Status :__ 400

__Body :__
```
{
  "status" : 400,
  "field" : "username",
  "error" : "already_accepted",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Invitations-API#invitation-already-accepted"
}
```

__Meaning :__ This username has already been invited in this campaign, and has already accepted the invitation, therefore he's already in the campaign.

__Solution :__ no need for a solution, just play.

## 403 errors

### Not authorized creation

__Status :__ 403

__Body :__
```
{
  "status" : 403,
  "field" : "username",
  "session_id" : "not_authorized"
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Invitations-API#not-authorized-creation"
}
```

__Meaning :__ You're trying to invite someone in a campaign you haven't created. Only the creator of a campaign can invite other people into it.

__Solution :__ Contact the creator of the campaign so he can create the invitation for you.

## 404 errors

### Campaign not found

__Field :__ `campaign_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

### Session not found

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

### Username not found

__Field :__ `username`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Invitations-API)

# Update of an invitation

1. [Example](https://github.com/jdr-tools/wiki/wiki/Invitations-API#example-1)
2. [400 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#400-errors-1)
3. [403 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#403-errors-1)
4. [404 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#404-errors-1)

## Example

### Request
```
PUT /invitations/<invitation ID>
Headers : {
  "Content-Type" : "application/json"
}
JSON Body : {
  "accepted" : "true"
}
```

### Response
```
Status : 200
JSON Body : {
  "message" : "updated",
  "item" : {
    "campaign_id": "<campaign ID>",
    "username" : "Babausse",
    "session_id" : "<session ID>",
    "accepted" : true
  }
}
```

## 400 errors

### Session ID not given

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

## 403 errors

### Not authorized update

__Status :__ 403

__Body :__
```
{
  "status" : 403,
  "field" : "session_id",
  "error" : "not_authorized",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Invitations-API#not-authorized-update"
```

__Meaning :__ Only the person the invitation is issued to can update it to be accepted. If you're seeing this message, you're not the one the invitation was destined to

__Solution :__ Get in touch with the person the invitation is issued to

## 404 errors

### Invitation not found

__Field :__ `invitation_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

### Session not found

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Invitations-API)

# Deletion of an invitation

1. [Example](https://github.com/jdr-tools/wiki/wiki/Invitations-API#example-2)
2. [400 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#400-errors-2)
3. [403 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#403-errors-2)
4. [404 errors](https://github.com/jdr-tools/wiki/wiki/Invitations-API#404-errors-2)

## Example

### Request
```
DELETE /invitations/<invitation ID>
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

## 400 errors

### Session ID not given

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#missing-parameter)

## 403 errors

### Not authorized deletion

__Status :__ 403

__Body :__
```
{
  "status" : 403,
  "field" : "session_id",
  "error" : "not_authorized",
  "docs" : "https://github.com/jdr-tools/wiki/wiki/Invitations-API#not-authorized-deletion"
```

__Meaning :__ Only the person the invitation is issued to, and the person issuing it can delete it. If you're seeing this message, you're neither of these two persons.

__Solution :__ Get in touch with one of the two persons that can delete this invitation.

## 404 errors

### Campaign not found

__Field :__ `campaign_id` (in the URL)

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

### Session not found

__Field :__ `session_id`

__See :__ [Generic error](https://github.com/jdr-tools/wiki/wiki/Errors-description#value-not-found)

[Back to top](https://github.com/jdr-tools/wiki/wiki/Invitations-API)