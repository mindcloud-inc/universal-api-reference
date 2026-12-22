# Storyblok: List Datasource Entries

Retrieves datasource entries from Storyblok by datasource.

```
POST https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/list-datasource-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storyblok `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/list-datasource-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasource": "product-labels"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/list-datasource-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasource": "product-labels"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datasource` | string | yes | The datasource slug to read entries from. Default: `product-labels`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cv": 1,
      "datasource_entries": [
        {
          "dimension_value": "string",
          "id": 1,
          "name": "Ava Chen",
          "value": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cv` | number | The cache version. |
| `datasource_entries` | array<object> | Entries for the requested datasource. |
| `datasource_entries[].dimension_value` | string | The dimension value when present. |
| `datasource_entries[].id` | number | The datasource entry ID. |
| `datasource_entries[].name` | string | The datasource entry name. |
| `datasource_entries[].value` | string | The datasource entry value. |

## Native endpoint

Through the native Storyblok API, this operation is `GET /datasource_entries` (base URL `https://api.storyblok.com/v2/cdn`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-datasource-entries.md) for the provider-specific parameters and requirements.

