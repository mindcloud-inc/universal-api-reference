# College Football Data: List Venues

Retrieves venues from College Football Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-venues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a College Football Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-venues/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-venues/run', {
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
      "capacity": 1,
      "city": "string",
      "constructionYear": 1,
      "countryCode": "string",
      "dome": true,
      "elevation": "string",
      "grass": true,
      "id": 1,
      "latitude": 1,
      "longitude": 1,
      "name": "Ava Chen",
      "state": "string",
      "timezone": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capacity` | number |  |
| `city` | string |  |
| `constructionYear` | number |  |
| `countryCode` | string |  |
| `dome` | boolean |  |
| `elevation` | string |  |
| `grass` | boolean |  |
| `id` | number |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `name` | string |  |
| `state` | string |  |
| `timezone` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native College Football Data API, this operation is `GET /venues` (base URL `https://api.collegefootballdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-venues.md) for the provider-specific parameters and requirements.

