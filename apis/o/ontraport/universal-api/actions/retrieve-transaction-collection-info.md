# Ontraport: Retrieve Transaction Collection Info

Retrieves collection info for transactions in Ontraport.

```
POST https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-transaction-collection-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ontraport `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-transaction-collection-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-transaction-collection-info/run', {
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
| `search` | string | no | Search the collection info response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cardViewSettings": {},
      "count": "string",
      "listFields": [
        "string"
      ],
      "listFieldSettings": [
        {}
      ],
      "sums": {},
      "viewMode": "string",
      "widgetSettings": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cardViewSettings` | object |  |
| `count` | string |  |
| `listFields` | array<string> |  |
| `listFieldSettings` | array<object> |  |
| `sums` | object |  |
| `viewMode` | string |  |
| `widgetSettings` | object |  |

## Native endpoint

Through the native Ontraport API, this operation is `GET /Invoices/getInfo` (base URL `https://api.ontraport.com/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-transaction-collection-info.md) for the provider-specific parameters and requirements.

