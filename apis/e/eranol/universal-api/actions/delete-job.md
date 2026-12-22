# Eranol: Delete Job

Deletes an existing processing job from Eranol.

```
POST https://connect.mindcloud.co/v2/universal/apps/eranol/actions/delete-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eranol `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eranol/actions/delete-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "job_id": "460719d5-d0ad-4fd8-a81c-ebc2435fbfaa"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eranol/actions/delete-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "job_id": "460719d5-d0ad-4fd8-a81c-ebc2435fbfaa"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `job_id` | string | yes | Job ID returned by an Eranol create action. Example: `460719d5-d0ad-4fd8-a81c-ebc2435fbfaa`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | string | Deleted Eranol job identifier. |

## Native endpoint

Through the native Eranol API, this operation is `DELETE /ffmpeg/jobs/:job_id` (base URL `https://eranol.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-job.md) for the provider-specific parameters and requirements.

