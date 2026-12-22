# Spoki: Retrieve Automation

Retrieves an automation by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoki/actions/retrieve-automation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoki `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoki/actions/retrieve-automation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoki/actions/retrieve-automation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The automation ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "automationGroups": [
        {}
      ],
      "createdDatetime": "2026-05-07T12:00:00.000Z",
      "firstMessageText": "string",
      "id": 1,
      "isActive": true,
      "isFavorite": true,
      "name": "Ava Chen",
      "updatedDatetime": "2026-05-07T12:00:00.000Z",
      "updatedUser": {},
      "webhookSet": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `automationGroups` | array<object> |  |
| `createdDatetime` | date |  |
| `firstMessageText` | string |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `isFavorite` | boolean |  |
| `name` | string |  |
| `updatedDatetime` | date |  |
| `updatedUser` | object |  |
| `webhookSet` | array<object> |  |

## Native endpoint

Through the native Spoki API, this operation is `GET /automations/{{id}}/` (base URL `https://api.spoki.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-automation.md) for the provider-specific parameters and requirements.

