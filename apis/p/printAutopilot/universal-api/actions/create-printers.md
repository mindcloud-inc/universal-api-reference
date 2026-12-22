# Print Autopilot: Create Printers

Creates printers in Print Autopilot.

```
POST https://connect.mindcloud.co/v2/universal/apps/printAutopilot/actions/create-printers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Print Autopilot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printAutopilot/actions/create-printers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printAutopilot/actions/create-printers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `items[]` | array<object> | no | Printer objects to create. |
| `items[].name` | string | no |  |
| `items[].paperSizes[]` | array<object> | no |  |
| `items[].paperSizes[].name` | string | no |  |
| `items[].paperSizes[].height` | number | no |  |
| `items[].paperSizes[].width` | number | no |  |
| `items[].paperSizes[].rawKind` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Print Autopilot API, this operation is `POST /printers` (base URL `https://printautopilot.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-printers.md) for the provider-specific parameters and requirements.

