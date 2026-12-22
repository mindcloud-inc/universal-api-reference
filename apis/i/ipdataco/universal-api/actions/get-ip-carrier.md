# ipdata.co: Get IP Carrier



```
POST https://connect.mindcloud.co/v2/universal/apps/ipdataco/actions/get-ip-carrier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ipdata.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ipdataco/actions/get-ip-carrier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ipdataco/actions/get-ip-carrier/run', {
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
| `ip` | string | no | The IP address to look up. Default: `69.78.70.144`. Example: `69.78.70.144`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mcc": "string",
      "mnc": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mcc` | string | Mobile country code. |
| `mnc` | string | Mobile network code. |
| `name` | string | Mobile carrier name. |

## Native endpoint

Through the native ipdata.co API, this operation is `GET /:ip/carrier` (base URL `https://api.ipdata.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ip-carrier.md) for the provider-specific parameters and requirements.

