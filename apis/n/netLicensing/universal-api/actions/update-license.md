# NetLicensing: Update License

Updates an existing license in NetLicensing.

```
POST https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/update-license/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetLicensing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/update-license/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/update-license/run', {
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
      "licenseeNumber": "string",
      "licenseTemplateNumber": "string",
      "lists": {},
      "number": "string",
      "transactionNumber": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | string |  |
| `licenseeNumber` | string |  |
| `licenseTemplateNumber` | string |  |
| `lists` | object |  |
| `number` | string |  |
| `transactionNumber` | string |  |
| `type` | string |  |

## Native endpoint

Through the native NetLicensing API, this operation is `POST /license/{licenseNumber}` (base URL `https://go.netlicensing.io/core/v2/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-license.md) for the provider-specific parameters and requirements.

