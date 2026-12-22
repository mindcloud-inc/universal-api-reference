# Dropbox Sign: Get Bulk Send Job

Retrieves a bulk send job from Dropbox Sign by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-bulk-send-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropbox Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-bulk-send-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bulk_send_job_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-bulk-send-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bulk_send_job_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bulk_send_job_id` | string | yes | The ID of the Bulk Send Job to retrieve. |
| `page` | number | no | Which page number of the Bulk Send Job to return. |
| `pageSize` | number | no | Number of objects to return per page. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Dropbox Sign API returns.

## Native endpoint

Through the native Dropbox Sign API, this operation is `GET /bulk_send_job/:bulk_send_job_id` (base URL `https://api.hellosign.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-send-job.md) for the provider-specific parameters and requirements.

