# PayWhirl: Delete Invoice

Deletes an existing invoice from PayWhirl.

```
POST https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/delete-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PayWhirl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/delete-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/delete-invoice/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "invoice": {
        "amountDue": 1,
        "customerId": 1,
        "deletedAt": "string",
        "id": 1,
        "status": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invoice.amountDue` | number |  |
| `invoice.customerId` | number |  |
| `invoice.deletedAt` | string |  |
| `invoice.id` | number |  |
| `invoice.status` | string |  |
| `status` | string |  |

## Native endpoint

Through the native PayWhirl API, this operation is `POST /delete/invoice` (base URL `https://api.paywhirl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-invoice.md) for the provider-specific parameters and requirements.

