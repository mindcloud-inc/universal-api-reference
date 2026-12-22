# Middesk: Retrieve an action

Retrieves an action from your Middesk account.

```
POST https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-action/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Middesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-action/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "objectId": "string",
    "objectType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-action/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "objectId": "string",
      "objectType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | ID of the action to retrieve. |
| `objectId` | string | yes | ID of the object associated with the action. |
| `objectType` | string | yes | Type of object associated with the action. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actors": [
        {}
      ],
      "createdAt": "string",
      "effects": [
        {}
      ],
      "id": "string",
      "metadata": {},
      "note": "string",
      "objectId": "string",
      "objectType": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actors` | array<object> |  |
| `createdAt` | string |  |
| `effects` | array<object> |  |
| `id` | string |  |
| `metadata` | object |  |
| `note` | string |  |
| `objectId` | string |  |
| `objectType` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Middesk API, this operation is `GET /actions/:id` (base URL `https://api.middesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-action.md) for the provider-specific parameters and requirements.

