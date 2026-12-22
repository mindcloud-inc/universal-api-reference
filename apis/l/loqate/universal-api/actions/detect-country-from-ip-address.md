# Loqate: Detect Country From IP Address

Detects a country from an IP address with Loqate.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/detect-country-from-ip-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/detect-country-from-ip-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/detect-country-from-ip-address/run', {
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
| `ipAddress` | string | no | The IP address to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "ipAddress": "string",
      "iso2": "string",
      "iso3": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `ipAddress` | string |  |
| `iso2` | string |  |
| `iso3` | string |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /Extras/Web/Ip2Country/v1.10/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-country-from-ip-address.md) for the provider-specific parameters and requirements.

