# OpenSea: Get Offers By Trait

Retrieves offers for a trait in OpenSea.

```
POST https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-offers-collection-trait/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenSea `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-offers-collection-trait/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-offers-collection-trait/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Unique string to identify a collection on OpenSea |
| `type` | string | no | Trait type (deprecated: use 'traits' parameter) |
| `value` | string | no | Trait value as string (deprecated: use 'traits' parameter) |
| `floatValue` | number | no | Trait value as float (deprecated: use 'traits' parameter) |
| `intValue` | number | no | Trait value as integer (deprecated: use 'traits' parameter) |
| `traits` | string | no | JSON array of trait filters. Each trait has 'traitType' and 'value' fields. Example: [{"traitType":"Background","value":"Red"},{"traitType":"Eyes","value":"Blue"}] |
| `limit` | number | no | Number of items to return per page |
| `nextValue` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object |  |

## Native endpoint

Through the native OpenSea API, this operation is `GET /api/v2/offers/collection/{slug}/traits` (base URL `https://api.opensea.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-offers-collection-trait.md) for the provider-specific parameters and requirements.

