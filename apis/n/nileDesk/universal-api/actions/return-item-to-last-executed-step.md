# NileDesk: Return Item To Last Executed Step

Returns an item to the last executed step in NileDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/nileDesk/actions/return-item-to-last-executed-step/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NileDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nileDesk/actions/return-item-to-last-executed-step/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "process_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nileDesk/actions/return-item-to-last-executed-step/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "process_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `form_fields` | object | no | Optional process form field values keyed by NileDesk field identifier. |
| `form_tables` | object | no | Optional embedded table payload keyed by collection name. |
| `process_id` | string | yes | The NileDesk process item to roll back. |
| `remarks` | string | no | Optional remarks to store with the rollback. |
| `step_id` | string | no | Optional NileDesk step identifier when rollback is step-scoped. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider message describing the result. |
| `success` | boolean | Whether NileDesk accepted the request. |

## Native endpoint

Through the native NileDesk API, this operation is `POST /ReturnItemToLastExecutedStep` (base URL `https://app.niledesk.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/return-item-to-last-executed-step.md) for the provider-specific parameters and requirements.

