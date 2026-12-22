# Sniffmail: Create Bulk Job

Creates a bulk email verification job in Sniffmail.

```
POST https://connect.mindcloud.co/v2/universal/apps/sniffmail/actions/create-bulk-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sniffmail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sniffmail/actions/create-bulk-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emails[]": [
      "ava@example.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sniffmail/actions/create-bulk-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emails[]": ["ava@example.com"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emails[]` | array<string> | yes | Provide one or more email addresses for Sniffmail to verify in this bulk job. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookUrl` | string | no | Optionally send the completed-job notification to this webhook URL. Example: `https://example.com/sniffmail-webhook`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobId": "string",
      "message": "string",
      "status": "string",
      "totalEmails": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobId` | string | The Sniffmail bulk job identifier returned after submission. |
| `message` | string | The provider confirmation message for the created job. |
| `status` | string | The initial Sniffmail job status. |
| `totalEmails` | number | How many email addresses were accepted into the bulk job. |

## Native endpoint

Through the native Sniffmail API, this operation is `POST /jobs` (base URL `https://api.sniffmail.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-bulk-job.md) for the provider-specific parameters and requirements.

