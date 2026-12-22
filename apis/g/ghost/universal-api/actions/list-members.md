# Ghost: List Members

Retrieves members from Ghost.

```
POST https://connect.mindcloud.co/v2/universal/apps/ghost/actions/list-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ghost `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ghost/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ghost/actions/list-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include` | string | no | Comma-separated related resources to include, such as labels or newsletters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarImage": "string",
      "canComment": true,
      "commenting": {
        "disabled": true,
        "disabledReason": {},
        "disabledUntil": {}
      },
      "comped": true,
      "createdAt": "string",
      "email": "ava@example.com",
      "emailCount": 1,
      "emailOpenedCount": 1,
      "emailOpenRate": {},
      "emailSuppression": {
        "info": {},
        "suppressed": true
      },
      "geolocation": {},
      "id": "string",
      "lastSeenAt": {},
      "name": "Ava Chen",
      "newsletters": [
        {
          "description": {},
          "id": "string",
          "name": "Ava Chen",
          "status": "string"
        }
      ],
      "note": {},
      "status": "string",
      "subscribed": true,
      "unsubscribeUrl": "https://example.com",
      "updatedAt": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarImage` | string |  |
| `canComment` | boolean |  |
| `commenting.disabled` | boolean |  |
| `commenting.disabledReason` | object |  |
| `commenting.disabledUntil` | object |  |
| `comped` | boolean |  |
| `createdAt` | string |  |
| `email` | string |  |
| `emailCount` | number |  |
| `emailOpenedCount` | number |  |
| `emailOpenRate` | object |  |
| `emailSuppression.info` | object |  |
| `emailSuppression.suppressed` | boolean |  |
| `geolocation` | object |  |
| `id` | string |  |
| `lastSeenAt` | object |  |
| `name` | string |  |
| `newsletters[].description` | object |  |
| `newsletters[].id` | string |  |
| `newsletters[].name` | string |  |
| `newsletters[].status` | string |  |
| `note` | object |  |
| `status` | string |  |
| `subscribed` | boolean |  |
| `unsubscribeUrl` | string |  |
| `updatedAt` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Ghost API, this operation is `GET /members/` (base URL `{{credentials.adminDomain}}/ghost/api/admin`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-members.md) for the provider-specific parameters and requirements.

