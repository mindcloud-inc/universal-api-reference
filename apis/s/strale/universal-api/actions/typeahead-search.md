# Strale: Typeahead Search

Finds capabilities or solutions in Strale by keyword.

```
POST https://connect.mindcloud.co/v2/universal/apps/strale/actions/typeahead-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Strale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strale/actions/typeahead-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strale/actions/typeahead-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `geo` | string | no | Optional geography filter. |
| `limit` | number | no | Maximum number of results to return. |
| `q` | string | yes | Search query. |
| `type` | string | no | Restrict results to capabilities or solutions. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "description": "string",
      "geography": "string",
      "name": "Ava Chen",
      "priceCents": 1,
      "slug": "string",
      "sqs": 1,
      "sqsLabel": "string",
      "stepCount": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Matched item category. |
| `description` | string | Matched item description. |
| `geography` | string | Geography scope. |
| `name` | string | Matched item name. |
| `priceCents` | number | Price in cents when available. |
| `slug` | string | Matched item slug. |
| `sqs` | number | Strale quality score. |
| `sqsLabel` | string | Human-readable quality label. |
| `stepCount` | number | Solution step count when available. |
| `type` | string | Matched item type. |

## Native endpoint

Through the native Strale API, this operation is `GET /v1/suggest/typeahead` (base URL `https://api.strale.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/typeahead-search.md) for the provider-specific parameters and requirements.

