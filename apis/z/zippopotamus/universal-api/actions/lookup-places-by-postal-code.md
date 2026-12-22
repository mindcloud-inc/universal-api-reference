# Zippopotamus: Look Up Places by Postal Code

Retrieves places in Zippopotamus by postal code.

```
POST https://connect.mindcloud.co/v2/universal/apps/zippopotamus/actions/lookup-places-by-postal-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zippopotamus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zippopotamus/actions/lookup-places-by-postal-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "US",
    "postalcode": "90210"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zippopotamus/actions/lookup-places-by-postal-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "US",
      "postalcode": "90210"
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
| `postalcode` | string | yes | Postal code to query for place data, such as 90210. Example: `90210`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "country abbreviation": "string",
      "places": [
        {}
      ],
      "post code": "string"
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
| `places` | array<object> |  |
| `post code` | string |  |

## Native endpoint

Through the native Zippopotamus API, this operation is `GET /{{country}}/{{postalcode}}` (base URL `https://api.zippopotam.us`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-places-by-postal-code.md) for the provider-specific parameters and requirements.

