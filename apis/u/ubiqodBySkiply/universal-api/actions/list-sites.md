# Ubiqod by Skiply: List Sites



```
POST https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-sites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ubiqod by Skiply `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-sites/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "city": "string",
      "country": "string",
      "distanceMargin": 1,
      "externalReferences": {},
      "id": "string",
      "label": "string",
      "latitude": 1,
      "longitude": 1,
      "state": "string",
      "street": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string | City. |
| `country` | string | Country. |
| `distanceMargin` | number | Distance margin in meters. |
| `externalReferences` | object | External reference map. |
| `id` | string | Site ID. |
| `label` | string | Site label. |
| `latitude` | number | Site latitude. |
| `longitude` | number | Site longitude. |
| `state` | string | State or region. |
| `street` | string | Street. |
| `zipCode` | string | ZIP or postal code. |

## Native endpoint

Through the native Ubiqod by Skiply API, this operation is `GET /sites/` (base URL `https://api.ubiqod.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sites.md) for the provider-specific parameters and requirements.

