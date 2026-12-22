# Zippopotamus: List Postal Codes by Place

Retrieves postal codes in Zippopotamus by place name.

```
POST https://connect.mindcloud.co/v2/universal/apps/zippopotamus/actions/list-postal-codes-by-place/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zippopotamus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zippopotamus/actions/list-postal-codes-by-place/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "US",
    "state": "MA",
    "place": "Belmont"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zippopotamus/actions/list-postal-codes-by-place/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "US",
      "state": "MA",
      "place": "Belmont"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | ISO 3166-1 alpha-2 country code, such as US. Example: `US`. |
| `state` | string | yes | Two-letter state or province abbreviation, such as MA. Example: `MA`. |
| `place` | string | yes | Place name, such as Belmont. Example: `Belmont`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "country abbreviation": "string",
      "place name": "Ava Chen",
      "places": [
        {}
      ],
      "state": "string",
      "state abbreviation": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `country abbreviation` | string |  |
| `place name` | string |  |
| `places` | array<object> |  |
| `state` | string |  |
| `state abbreviation` | string |  |

## Native endpoint

Through the native Zippopotamus API, this operation is `GET /{{country}}/{{state}}/{{place}}` (base URL `https://api.zippopotam.us`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-postal-codes-by-place.md) for the provider-specific parameters and requirements.

