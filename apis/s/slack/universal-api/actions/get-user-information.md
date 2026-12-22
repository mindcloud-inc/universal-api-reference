# Slack: Get User Information

Retrieves user details from a Slack workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/slack/actions/get-user-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Slack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slack/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/slack/actions/get-user-information/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "user": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `user` | list | yes | User to get info on |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeLocale` | boolean | no | Set this to true to receive the locale for this user. Defaults to false |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "deleted": true,
      "has2fa": true,
      "id": "string",
      "isAdmin": true,
      "isAppUser": true,
      "isBot": true,
      "isEmailConfirmed": true,
      "isOwner": true,
      "isPrimaryOwner": true,
      "isRestricted": true,
      "isUltraRestricted": true,
      "name": "Ava Chen",
      "profile": {
        "avatarHash": "string",
        "displayName": "Ava Chen",
        "displayNameNormalized": "Ava Chen",
        "email": "ava@example.com",
        "image192": "string",
        "image24": "string",
        "image32": "string",
        "image48": "string",
        "image512": "string",
        "image72": "string",
        "phone": "string",
        "realName": "Ava Chen",
        "realNameNormalized": "Ava Chen",
        "skype": "string",
        "statusEmoji": "string",
        "statusExpiration": 1,
        "statusText": "string",
        "statusTextCanonical": "string",
        "team": "string",
        "title": "string"
      },
      "realName": "Ava Chen",
      "teamId": "string",
      "tz": "string",
      "tzLabel": "string",
      "tzOffset": 1,
      "updated": 1,
      "whoCanShareContactCard": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `deleted` | boolean |  |
| `has2fa` | boolean |  |
| `id` | string |  |
| `isAdmin` | boolean |  |
| `isAppUser` | boolean |  |
| `isBot` | boolean |  |
| `isEmailConfirmed` | boolean |  |
| `isOwner` | boolean |  |
| `isPrimaryOwner` | boolean |  |
| `isRestricted` | boolean |  |
| `isUltraRestricted` | boolean |  |
| `name` | string |  |
| `profile.avatarHash` | string |  |
| `profile.displayName` | string |  |
| `profile.displayNameNormalized` | string |  |
| `profile.email` | string |  |
| `profile.image192` | string |  |
| `profile.image24` | string |  |
| `profile.image32` | string |  |
| `profile.image48` | string |  |
| `profile.image512` | string |  |
| `profile.image72` | string |  |
| `profile.phone` | string |  |
| `profile.realName` | string |  |
| `profile.realNameNormalized` | string |  |
| `profile.skype` | string |  |
| `profile.statusEmoji` | string |  |
| `profile.statusExpiration` | number |  |
| `profile.statusText` | string |  |
| `profile.statusTextCanonical` | string |  |
| `profile.team` | string |  |
| `profile.title` | string |  |
| `realName` | string |  |
| `teamId` | string |  |
| `tz` | string |  |
| `tzLabel` | string |  |
| `tzOffset` | number |  |
| `updated` | number |  |
| `whoCanShareContactCard` | string |  |

## Native endpoint

Through the native Slack API, this operation is `GET users.info` (base URL `https://slack.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-information.md) for the provider-specific parameters and requirements.

