# XPS Ship: List Integrated Quoting Options

Retrieves integrated quoting options from XPS Ship.

```
POST https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/list-integrated-quoting-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XPS Ship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/list-integrated-quoting-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/list-integrated-quoting-options/run', {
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
      "carrierCode": "string",
      "integratedQuotingOptions": [
        {}
      ],
      "name": "Ava Chen",
      "packageTypeCode": "string",
      "serviceCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrierCode` | string |  |
| `integratedQuotingOptions` | array<object> |  |
| `name` | string |  |
| `packageTypeCode` | string |  |
| `serviceCode` | string |  |

## Native endpoint

Through the native XPS Ship API, this operation is `GET /restapi/v1/customers/:customerId/integratedQuotingOptions` (base URL `https://xpsshipper.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-integrated-quoting-options.md) for the provider-specific parameters and requirements.

