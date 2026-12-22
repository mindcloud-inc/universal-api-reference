# Numverify: List Supported Countries

Retrieves supported countries and dialing codes from Numverify.

```
POST https://connect.mindcloud.co/v2/universal/apps/numverify/actions/list-supported-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Numverify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/numverify/actions/list-supported-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/numverify/actions/list-supported-countries/run', {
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
      "countryCode": "string",
      "countryName": "Ava Chen",
      "diallingCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryCode` | string |  |
| `countryName` | string |  |
| `diallingCode` | string |  |

## Native endpoint

Through the native Numverify API, this operation is `GET /countries` (base URL `https://apilayer.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-countries.md) for the provider-specific parameters and requirements.

