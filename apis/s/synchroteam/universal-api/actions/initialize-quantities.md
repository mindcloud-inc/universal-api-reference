# Synchroteam: Initialize Quantities

Initializes part quantities in Synchroteam stock depots.

```
POST https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/initialize-quantities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Synchroteam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/initialize-quantities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "payload": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/initialize-quantities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "payload": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `payload` | object | yes | Request body payload for updating inventory quantities (per docs). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "errors": [
        {
          "depot": "string",
          "parts": [
            {
              "quantity": 1,
              "reference": "string"
            }
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `errors[].depot` | string |  |
| `errors[].parts[].quantity` | number |  |
| `errors[].parts[].reference` | string |  |

## Native endpoint

Through the native Synchroteam API, this operation is `PUT /Api/v2/Inventory/Quantities` (base URL `https://ws.synchroteam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/initialize-quantities.md) for the provider-specific parameters and requirements.

