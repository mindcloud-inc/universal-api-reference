# Detrack: Batch Delete Jobs

Deletes multiple jobs from Detrack at once.

```
POST https://connect.mindcloud.co/v2/universal/apps/detrack/actions/batch-delete-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Detrack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/detrack/actions/batch-delete-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/detrack/actions/batch-delete-jobs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data[]` | array<object> | yes | Array of job identity objects to delete. Use Detrack job ids for the most reliable batch delete behavior. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "doNumber": "string",
      "ok": true,
      "type": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `doNumber` | string |  |
| `ok` | boolean |  |
| `type` | object |  |

## Native endpoint

Through the native Detrack API, this operation is `DELETE /dn/jobs` (base URL `https://app.detrack.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-delete-jobs.md) for the provider-specific parameters and requirements.

