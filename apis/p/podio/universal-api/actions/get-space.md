# Podio: Get Space

Retrieves an existing space from Podio.

```
POST https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-space/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-space/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "123456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `spaceId` | number | yes | The space ID. Example: `123456`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoJoin": true,
      "createdBy": {},
      "createdOn": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "isOverdue": true,
      "itemAccountingInfo": {},
      "name": "Ava Chen",
      "org": {},
      "orgId": 1,
      "owner": {},
      "postOnNewApp": true,
      "postOnNewMember": true,
      "premium": true,
      "privacy": "string",
      "push": {},
      "rights": [
        "string"
      ],
      "role": "string",
      "sharefileVaultUrl": "https://example.com",
      "spaceId": 1,
      "subscribed": true,
      "tier": "string",
      "type": "string",
      "url": "https://example.com",
      "urlLabel": "https://example.com",
      "v8EngineUpdated": true,
      "video": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoJoin` | boolean |  |
| `createdBy` | object |  |
| `createdOn` | date |  |
| `description` | string |  |
| `isOverdue` | boolean |  |
| `itemAccountingInfo` | object |  |
| `name` | string |  |
| `org` | object |  |
| `orgId` | number |  |
| `owner` | object |  |
| `postOnNewApp` | boolean |  |
| `postOnNewMember` | boolean |  |
| `premium` | boolean |  |
| `privacy` | string |  |
| `push` | object |  |
| `rights` | array<string> |  |
| `role` | string |  |
| `sharefileVaultUrl` | string |  |
| `spaceId` | number |  |
| `subscribed` | boolean |  |
| `tier` | string |  |
| `type` | string |  |
| `url` | string |  |
| `urlLabel` | string |  |
| `v8EngineUpdated` | boolean |  |
| `video` | string |  |

## Native endpoint

Through the native Podio API, this operation is `GET /space/:space_id` (base URL `https://api.podio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-space.md) for the provider-specific parameters and requirements.

