# Merit: Get Sales Invoice Details



```
POST https://connect.mindcloud.co/v2/universal/apps/merit/actions/get-sales-invoice-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Merit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/get-sales-invoice-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "Id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merit/actions/get-sales-invoice-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "Id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `Id` | string | yes | Sales invoice ID from Merit docs. |
| `AddAttachment` | boolean | no | Include attachment file content when true. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Attachment": {},
      "Header": {},
      "Lines": [
        {}
      ],
      "Payments": [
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
| `Attachment` | object |  |
| `Header` | object |  |
| `Lines` | array<object> |  |
| `Payments` | array<object> |  |

## Native endpoint

Through the native Merit API, this operation is `POST v2/getinvoice` (base URL `https://aktiva.merit.ee/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sales-invoice-details.md) for the provider-specific parameters and requirements.

