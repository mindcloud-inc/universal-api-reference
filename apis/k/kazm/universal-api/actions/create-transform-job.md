# Kazm: Create Transform Job

Creates a transform job in Kazm.

```
POST https://connect.mindcloud.co/v2/universal/apps/kazm/actions/create-transform-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kazm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kazm/actions/create-transform-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "config": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kazm/actions/create-transform-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "config": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | object | yes | Transform job configuration payload. |
| `inputDatasetId` | string | no | Dataset ID to use as the input dataset. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "id": "string",
      "organization_id": "string",
      "output_dataset_id": "string",
      "status": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `id` | string |  |
| `organization_id` | string |  |
| `output_dataset_id` | string |  |
| `status` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Kazm API, this operation is `POST /transform-jobs` (base URL `https://api.lightningrod.ai/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-transform-job.md) for the provider-specific parameters and requirements.

