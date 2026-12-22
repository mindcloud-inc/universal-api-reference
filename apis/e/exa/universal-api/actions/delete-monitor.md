# Exa: Delete Monitor

Deletes an existing monitor from Exa.

```
POST https://connect.mindcloud.co/v2/universal/apps/exa/actions/delete-monitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Exa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exa/actions/delete-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exa/actions/delete-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Monitor identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "metadata": {},
      "name": "Ava Chen",
      "nextRunAt": "2026-05-07T12:00:00.000Z",
      "outputSchema": {},
      "search": {},
      "status": "string",
      "trigger": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "webhook": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp. |
| `id` | string | Unique monitor identifier. |
| `metadata` | object | Custom metadata. |
| `name` | string | Monitor display name. |
| `nextRunAt` | date | Next scheduled run timestamp. |
| `outputSchema` | object | Structured output schema configuration. |
| `search` | object | Search configuration. |
| `status` | string | Monitor status. |
| `trigger` | object | Interval trigger configuration. |
| `updatedAt` | date | Last update timestamp. |
| `webhook` | object | Webhook configuration. |

## Native endpoint

Through the native Exa API, this operation is `DELETE /monitors/:id` (base URL `https://api.exa.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-monitor.md) for the provider-specific parameters and requirements.

