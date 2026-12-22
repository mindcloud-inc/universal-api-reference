# Openlayer: List Version Results

Retrieves results for a version in Openlayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-version-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-version-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "versionId": "67ef0916-c639-4a06-9309-62e906234bb7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-version-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "versionId": "67ef0916-c639-4a06-9309-62e906234bb7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `versionId` | string | yes | The project version ID. Default: `67ef0916-c639-4a06-9309-62e906234bb7`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_meta": {
        "page": 1,
        "perPage": 1,
        "totalItems": 1,
        "totalPages": 1
      },
      "items": [
        {
          "dateCreated": "string",
          "dateUpdated": "string",
          "goalId": "string",
          "id": "string",
          "status": "string"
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
| `_meta.page` | number |  |
| `_meta.perPage` | number |  |
| `_meta.totalItems` | number |  |
| `_meta.totalPages` | number |  |
| `items[].dateCreated` | string |  |
| `items[].dateUpdated` | string |  |
| `items[].goalId` | string |  |
| `items[].id` | string |  |
| `items[].status` | string |  |

## Native endpoint

Through the native Openlayer API, this operation is `GET /versions/:versionId/results` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-version-results.md) for the provider-specific parameters and requirements.

