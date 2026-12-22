# Bouncify: Delete Bulk Email List

Deletes a bulk email list from Bouncify.

```
POST https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/delete-bulk-email-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bouncify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/delete-bulk-email-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/delete-bulk-email-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Bulk verification job id to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobId": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobId` | string | Bulk verification job identifier that was deleted. |
| `message` | string | Provider message describing the delete result. |
| `success` | boolean | Whether the delete request succeeded. |

## Native endpoint

Through the native Bouncify API, this operation is `DELETE /bulk/:job_id` (base URL `https://api.bouncify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-bulk-email-list.md) for the provider-specific parameters and requirements.

