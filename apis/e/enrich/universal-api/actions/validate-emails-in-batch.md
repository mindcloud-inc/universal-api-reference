# Enrich.so: Validate Emails in Batch

Creates a batch email validation job in Enrich.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/validate-emails-in-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/validate-emails-in-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emails[]": [
      "sarah.chen@stripe.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/validate-emails-in-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emails[]": ["sarah.chen@stripe.com"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emails[]` | array<string> | yes | Email addresses to validate in batch. Default: `["sarah.chen@stripe.com"]`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookUrl` | string | no | Optional callback URL for batch completion. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchId": "string",
      "duplicatesRemoved": 1,
      "itemCount": 1,
      "originalCount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchId` | string | Batch identifier returned for the validation job. |
| `duplicatesRemoved` | number | Number of duplicate emails removed. |
| `itemCount` | number | Number of unique items accepted in the batch. |
| `originalCount` | number | Number of submitted items before deduplication. |
| `status` | string | Initial batch status. |

## Native endpoint

Through the native Enrich.so API, this operation is `POST /email-validation/batch` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-emails-in-batch.md) for the provider-specific parameters and requirements.

