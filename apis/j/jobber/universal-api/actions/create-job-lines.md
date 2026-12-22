# Jobber: Create Job Lines



```
POST https://connect.mindcloud.co/v2/universal/apps/jobber/actions/create-job-lines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jobber `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jobber/actions/create-job-lines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string",
    "lineItems": "[{\"name\":\"Labor\",\"quantity\":1,\"unitPrice\":100}]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jobber/actions/create-job-lines/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string",
      "lineItems": "[{\"name\":\"Labor\",\"quantity\":1,\"unitPrice\":100}]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Jobber job ID that will receive the line items. |
| `lineItems` | string | yes | JSON array of JobCreateLineItemAttributes. Example: `[{"name":"Labor","quantity":1,"unitPrice":100}]`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Jobber API returns.

## Native endpoint

Through the native Jobber API, this operation is `POST graphql` (base URL `https://api.getjobber.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-job-lines.md) for the provider-specific parameters and requirements.

