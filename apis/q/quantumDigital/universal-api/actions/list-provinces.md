# Quantum Digital: List Provinces



```
POST https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-provinces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantum Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-provinces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-provinces/run', {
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
      "alt": [
        "string"
      ],
      "country": "string",
      "name": "Ava Chen",
      "short": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alt` | array<string> | Alternate names for the province or state. |
| `country` | string | Country code for the province or state. |
| `name` | string | Province or state name. |
| `short` | string | Province or state code. |

## Native endpoint

Through the native Quantum Digital API, this operation is `GET /utils/provinces?countryCodes=US,CA&excludeUST=1` (base URL `https://api.quantumdigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-provinces.md) for the provider-specific parameters and requirements.

