# Byteplant Address Validator: Search Address Suggestions

Finds address suggestions in Byteplant Address Validator.

```
POST https://connect.mindcloud.co/v2/universal/apps/byteplantAddressValidator/actions/search-address-suggestions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Byteplant Address Validator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/byteplantAddressValidator/actions/search-address-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string",
    "countryCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/byteplantAddressValidator/actions/search-address-suggestions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string",
      "countryCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Freeform address text to match against Byteplant suggestions. |
| `countryCode` | string | yes | Two-letter ISO 3166-1 country code. Use XX for international. |
| `matchLevel` | string | no | Optional suggestion granularity: locality, street, building, or subbuilding. |
| `locale` | string | no | Output language for countries with multiple postal languages. |
| `maxResults` | number | no | Maximum number of suggestions to return. Default: `5`. |
| `timeout` | number | no | Request timeout in seconds. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Human-readable address suggestion. |
| `id` | string | Suggestion identifier used by Get Address Details. |

## Native endpoint

Through the native Byteplant Address Validator API, this operation is `GET /api/search` (base URL `https://api.address-validator.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-address-suggestions.md) for the provider-specific parameters and requirements.

