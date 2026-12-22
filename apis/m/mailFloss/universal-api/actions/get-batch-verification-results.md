# MailFloss: Get Batch Verification Results

Retrieves batch email verification results from MailFloss.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/get-batch-verification-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailFloss `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/get-batch-verification-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "next": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/get-batch-verification-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "next": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Batch verification job ID. |
| `next` | number | yes | Next page of results to fetch. |
| `perPage` | number | no | Number of results to return per page. Max 1000; defaults to 100. Default: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "completedAt": "string",
          "domain": "string",
          "email": "ava@example.com",
          "passed": true,
          "processed": true,
          "reason": "string",
          "status": "string",
          "suggestion": "string"
        }
      ],
      "next": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Batch verification result rows. |
| `data[].completedAt` | string | When verification completed. |
| `data[].domain` | string | Email domain. |
| `data[].email` | string | Verified email address. |
| `data[].passed` | boolean | Whether the email address passed verification. |
| `data[].processed` | boolean | Whether the email address was processed. |
| `data[].reason` | string | Verification category. |
| `data[].status` | string | Verification status. |
| `data[].suggestion` | string | Suggested email address, if available. |
| `next` | string | Next page token or link for additional results. |

## Native endpoint

Through the native MailFloss API, this operation is `GET /batch-verify/:id/results` (base URL `https://api.mailfloss.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-verification-results.md) for the provider-specific parameters and requirements.

