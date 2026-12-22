# People Data Labs: Clean Location



```
POST https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/clean-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a People Data Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/clean-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": "san francisco, california, united states"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/clean-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "location": "san francisco, california, united states"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | yes | Unformatted location string to standardize into canonical location data. Default: `san francisco, california, united states`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "continent": "string",
      "country": "string",
      "geo": "string",
      "locality": "string",
      "metro": "string",
      "name": "Ava Chen",
      "region": "string",
      "status": 1,
      "subregion": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `continent` | string |  |
| `country` | string |  |
| `geo` | string |  |
| `locality` | string |  |
| `metro` | string |  |
| `name` | string |  |
| `region` | string |  |
| `status` | number |  |
| `subregion` | string |  |
| `type` | string |  |

## Native endpoint

Through the native People Data Labs API, this operation is `GET /location/clean` (base URL `https://api.peopledatalabs.com/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/clean-location.md) for the provider-specific parameters and requirements.

