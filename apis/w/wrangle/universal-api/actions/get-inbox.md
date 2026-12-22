# Wrangle: Get Inbox



```
POST https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inbox/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wrangle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inbox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inboxId": "inbox_uuid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inbox/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inboxId": "inbox_uuid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inboxId` | string | yes | The Wrangle inbox ID. Example: `inbox_uuid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "inbox": {
        "createdAt": "string",
        "creatorId": "string",
        "defaultUserRole": "string",
        "description": {},
        "id": "string",
        "name": "Ava Chen",
        "status": "string",
        "updatedAt": "string",
        "userRoles": [
          {
            "role": "string",
            "userId": "string"
          }
        ]
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `inbox.createdAt` | string |  |
| `inbox.creatorId` | string |  |
| `inbox.defaultUserRole` | string |  |
| `inbox.description` | object |  |
| `inbox.id` | string |  |
| `inbox.name` | string |  |
| `inbox.status` | string |  |
| `inbox.updatedAt` | string |  |
| `inbox.userRoles[].role` | string |  |
| `inbox.userRoles[].userId` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Wrangle API, this operation is `GET /inboxes/:inboxId` (base URL `https://slack.wrangle.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inbox.md) for the provider-specific parameters and requirements.

