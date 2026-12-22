# NetLicensing: Update Licensee

Updates an existing licensee in NetLicensing.

```
POST https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/update-licensee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetLicensing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/update-licensee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/update-licensee/run', {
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
      "active": "string",
      "lists": {},
      "name": "Ava Chen",
      "number": "string",
      "productNumber": "string",
      "type": "string",
      "warningLevelSummary": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | string |  |
| `lists` | object |  |
| `name` | string |  |
| `number` | string |  |
| `productNumber` | string |  |
| `type` | string |  |
| `warningLevelSummary` | string |  |

## Native endpoint

Through the native NetLicensing API, this operation is `POST /licensee/{licenseeNumber}` (base URL `https://go.netlicensing.io/core/v2/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-licensee.md) for the provider-specific parameters and requirements.

