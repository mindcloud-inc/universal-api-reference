# IPInfo: Get Lite My IP Details



```
POST https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/get-lite-my-ip-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IPInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/get-lite-my-ip-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/get-lite-my-ip-details/run', {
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
      "asDomain": "string",
      "asn": "string",
      "asName": "Ava Chen",
      "continent": "string",
      "continentCode": "string",
      "country": "string",
      "countryCode": "string",
      "ip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asDomain` | string |  |
| `asn` | string |  |
| `asName` | string |  |
| `continent` | string |  |
| `continentCode` | string |  |
| `country` | string |  |
| `countryCode` | string |  |
| `ip` | string |  |

## Native endpoint

Through the native IPInfo API, this operation is `GET /lite/me` (base URL `https://api.ipinfo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lite-my-ip-details.md) for the provider-specific parameters and requirements.

