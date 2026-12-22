# Dachser: Get Transport Order Labels

Retrieves labels for an existing transport order in Dachser.

```
POST https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-transport-order-labels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dachser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-transport-order-labels/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-transport-order-labels/run', {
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
| `id` | number | yes | DACHSER transport order ID. |
| `labelFormat` | string | no | Label format. Use P for PDF or Z for Zebra Printer Language. Default: `P`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "label": "string",
      "links": [
        {}
      ],
      "messages": [
        "string"
      ],
      "ssccs": [
        "string"
      ],
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `label` | string |  |
| `links` | array<object> |  |
| `messages` | array<string> |  |
| `ssccs` | array<string> |  |
| `state` | string |  |

## Native endpoint

Through the native Dachser API, this operation is `POST /rest/v2/transportorders/{id}/labels` (base URL `https://api-gateway.dachser.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transport-order-labels.md) for the provider-specific parameters and requirements.

