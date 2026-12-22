# GrowthBook: Bulk create or update experiment templates

Bulk creates or updates experiment templates in GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/bulk-import-experiment-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/bulk-import-experiment-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templates[]": [
      "sample"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/bulk-import-experiment-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templates[]": ["sample"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templates[]` | array<object> | yes | Default: `["sample"]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "added": 1,
      "updated": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `added` | number |  |
| `updated` | number |  |

## Native endpoint

Through the native GrowthBook API, this operation is `POST /experiment-templates/bulk-import` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-import-experiment-templates.md) for the provider-specific parameters and requirements.

