# Datastreamer: Count Job DVU Usage

Retrieves DVU usage for jobs from Datastreamer.

```
POST https://connect.mindcloud.co/v2/universal/apps/datastreamer/actions/count-job-dvu-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datastreamer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datastreamer/actions/count-job-dvu-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "job_ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datastreamer/actions/count-job-dvu-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "job_ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `job_ids[]` | array<string> | yes | Job IDs to include in the DVU usage count. |
| `group_by` | string | no | Optional grouping mode, for example DataSource. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Datastreamer API returns.

## Native endpoint

Through the native Datastreamer API, this operation is `POST /api/v2/customer-usage/jobs` (base URL `https://api.platform.datastreamer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-job-dvu-usage.md) for the provider-specific parameters and requirements.

