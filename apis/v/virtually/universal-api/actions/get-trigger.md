# Virtually: Get Trigger

Retrieves a trigger from your Virtually workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/virtually/actions/get-trigger/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Virtually `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/virtually/actions/get-trigger/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "triggerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/virtually/actions/get-trigger/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "triggerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `triggerId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clauses": [
        {}
      ],
      "createdBy": "string",
      "cronSchedule": "string",
      "description": "string",
      "logicalOp": "string",
      "name": "Ava Chen",
      "orgId": "string",
      "triggerId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clauses` | array<object> |  |
| `createdBy` | string |  |
| `cronSchedule` | string |  |
| `description` | string |  |
| `logicalOp` | string |  |
| `name` | string |  |
| `orgId` | string |  |
| `triggerId` | string |  |

## Native endpoint

Through the native Virtually API, this operation is `GET /api/v2/orgs/:orgId/triggers/:triggerId` (base URL `https://app.tryvirtually.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-trigger.md) for the provider-specific parameters and requirements.

