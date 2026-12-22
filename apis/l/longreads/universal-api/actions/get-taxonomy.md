# Longreads: Get Taxonomy

Retrieves a taxonomy definition from Longreads.

```
POST https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-taxonomy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Longreads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-taxonomy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taxonomy": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-taxonomy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taxonomy": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taxonomy` | string | yes | The taxonomy slug to retrieve, such as category. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "name": "Ava Chen",
      "rest_base": "string",
      "slug": "string",
      "types": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `name` | string |  |
| `rest_base` | string |  |
| `slug` | string |  |
| `types` | array<string> |  |

## Native endpoint

Through the native Longreads API, this operation is `GET /wp/v2/taxonomies/{taxonomy}` (base URL `https://longreads.com/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-taxonomy.md) for the provider-specific parameters and requirements.

