# Airlabs: List Time Zones

Retrieves time zone records from Airlabs.

```
POST https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/list-time-zones/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airlabs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/list-time-zones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/list-time-zones/run', {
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
      "country_code": "string",
      "dst": 1,
      "gmt": 1,
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country_code` | string | Country ISO 2 code. |
| `dst` | number | Daylight saving offset. |
| `gmt` | number | GMT offset. |
| `timezone` | string | Timezone identifier. |

## Native endpoint

Through the native Airlabs API, this operation is `GET /timezones` (base URL `https://airlabs.co/api/v9`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-zones.md) for the provider-specific parameters and requirements.

