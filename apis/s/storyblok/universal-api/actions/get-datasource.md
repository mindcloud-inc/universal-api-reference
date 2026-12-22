# Storyblok: Get Datasource

Retrieves a Storyblok datasource by slug.

```
POST https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-datasource/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storyblok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-datasource/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasourceId": "product-labels"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-datasource/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasourceId": "product-labels"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datasourceId` | string | yes | The datasource slug. Default: `product-labels`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "datasource": {
        "dimensions": [
          "string"
        ],
        "id": 1,
        "name": "Ava Chen",
        "slug": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datasource` | object | The requested datasource. |
| `datasource.dimensions` | array<string> | Datasource dimensions when configured. |
| `datasource.id` | number | The datasource ID. |
| `datasource.name` | string | The datasource name. |
| `datasource.slug` | string | The datasource slug. |

## Native endpoint

Through the native Storyblok API, this operation is `GET /datasource/:datasourceId` (base URL `https://api.storyblok.com/v2/cdn`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-datasource.md) for the provider-specific parameters and requirements.

