# GrowthBook: Delete a variation screenshot

Deletes a variation screenshot from GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/delete-variation-screenshot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/delete-variation-screenshot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "prj_19g6smo332up7",
    "variationId": "0",
    "path": "sample"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/delete-variation-screenshot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "prj_19g6smo332up7",
      "variationId": "0",
      "path": "sample"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `prj_19g6smo332up7`. |
| `variationId` | string | yes | Default: `0`. |
| `path` | string | yes | The screenshot path/URL to delete (from upload response) Default: `sample`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GrowthBook API returns.

## Native endpoint

Through the native GrowthBook API, this operation is `DELETE /experiments/:id/variation/:variationId/screenshot` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-variation-screenshot.md) for the provider-specific parameters and requirements.

