# Trello Universal API Examples

These examples use the MindCloud API key and Trello connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Member

Retrieves a member from Trello.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trello/actions/get-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trello/actions/get-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "aaBlockSyncUntil": {},
      "aaEmail": {},
      "aaEnrolledDate": {},
      "aaId": "string",
      "activityBlocked": true,
      "avatarHash": "string",
      "avatarSource": "string",
      "avatarUrl": "https://example.com",
      "bio": "string",
      "bioData": {},
      "confirmed": true,
      "credentialsRemovedCount": 1,
      "dateLastActive": "string",
      "dateLastImpression": "string",
      "domainClaimed": {},
      "email": "ava@example.com",
      "fullName": "Ava Chen",
      "gravatarHash": "string",
      "id": "string",
      "idBoards": [
        "string"
      ],
      "idEnterprise": {},
      "idMemberReferrer": "string",
      "idOrganizations": [
        "string"
      ],
      "initials": "string",
      "isAaMastered": true,
      "ixUpdate": "string",
      "limits": {
        "boards": {
          "totalPerMember": {
            "disableAt": 1,
            "status": "string",
            "warnAt": 1
          }
        },
        "orgs": {
          "totalPerMember": {
            "disableAt": 1,
            "status": "string",
            "warnAt": 1
          }
        }
      },
      "loginTypes": [
        "string"
      ],
      "marketingOptIn": {
        "date": "string",
        "optedIn": true
      },
      "memberType": "string",
      "nodeId": "string",
      "nonPublicAvailable": true,
      "oneTimeMessagesDismissed": [
        "string"
      ],
      "prefs": {
        "colorBlind": true,
        "keyboardShortcutsEnabled": true,
        "locale": "string",
        "minutesBeforeDeadlineToNotify": 1,
        "minutesBetweenSummaries": 1,
        "privacy": {
          "avatar": "string",
          "fullName": "Ava Chen"
        },
        "sendSummaries": true
      },
      "sessionType": {},
      "status": "string",
      "uploadedAvatarHash": {},
      "uploadedAvatarUrl": {},
      "url": "https://example.com",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Member action reference](actions/get-member.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trello/latest/actions/get-member).

## Add Attachment to Card

Adds an attachment to a Trello card.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trello/actions/add-attachment-to-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trello/actions/add-attachment-to-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "idMember": "string",
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Add Attachment to Card action reference](actions/add-attachment-to-card.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trello/latest/actions/add-attachment-to-card).
