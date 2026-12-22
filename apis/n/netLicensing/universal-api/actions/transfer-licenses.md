# NetLicensing: Transfer Licenses

Transfers licenses between licensees in NetLicensing.

```
POST https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/transfer-licenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetLicensing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/transfer-licenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/transfer-licenses/run', {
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
      "number": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `number` | string |  |
| `status` | string |  |

## Native endpoint

Through the native NetLicensing API, this operation is `POST /licensee/{licenseeNumber}/transfer` (base URL `https://go.netlicensing.io/core/v2/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/transfer-licenses.md) for the provider-specific parameters and requirements.

