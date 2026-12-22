# Faithlife: Get Group

Retrieves a group from Faithlife.

```
POST https://connect.mindcloud.co/v2/universal/apps/faithlife/actions/get-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Faithlife `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faithlife/actions/get-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/faithlife/actions/get-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The Faithlife group ID or token to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "avatarUrls": {},
      "groupId": "string",
      "isPinned": true,
      "kind": "string",
      "name": "Ava Chen",
      "preferredMembershipKind": "string",
      "privacy": "string",
      "timeZone": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `avatarUrls` | object |  |
| `groupId` | string |  |
| `isPinned` | boolean |  |
| `kind` | string |  |
| `name` | string |  |
| `preferredMembershipKind` | string |  |
| `privacy` | string |  |
| `timeZone` | string |  |
| `token` | string |  |

## Native endpoint

Through the native Faithlife API, this operation is `GET /groups/:groupId` (base URL `https://accountsapi.logos.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group.md) for the provider-specific parameters and requirements.

