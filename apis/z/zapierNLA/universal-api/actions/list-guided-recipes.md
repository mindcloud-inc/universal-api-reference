# Zapier NLA: List Guided Recipes



```
POST https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-guided-recipes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zapier NLA `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-guided-recipes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tags[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-guided-recipes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tags[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Optional search term for guided recipe suggestions. |
| `count` | number | no | Maximum number of guided recipes to return. Default: `5`. |
| `tags[]` | array<string> | yes | Tags used by Zapier to suggest relevant guided recipes. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "name": "Ava Chen",
      "results": [
        {}
      ],
      "url": "https://example.com"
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
| `results` | array<object> |  |
| `url` | string |  |

## Native endpoint

Through the native Zapier NLA API, this operation is `GET /api/v1/search/zaps/` (base URL `https://actions.zapier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-guided-recipes.md) for the provider-specific parameters and requirements.

