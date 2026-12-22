# IQAir AirVisual: List Cities



```
POST https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/list-cities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IQAir AirVisual `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/list-cities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "USA",
    "state": "California"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/list-cities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "USA",
      "state": "California"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | Country name exactly as returned by the List Countries action. Example: `USA`. |
| `state` | string | yes | State name exactly as returned by the List States action. Example: `California`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string | City name returned for the selected state and country. |

## Native endpoint

Through the native IQAir AirVisual API, this operation is `GET /v2/cities` (base URL `https://api.airvisual.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cities.md) for the provider-specific parameters and requirements.

