# Natif.ai: View Monthly Workflow Usage

Retrieves monthly usage details for a Natif.ai workflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/natifai/actions/view-monthly-workflow-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Natif.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/natifai/actions/view-monthly-workflow-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowId": "string",
    "start": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/natifai/actions/view-monthly-workflow-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowId": "string",
      "start": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowId` | string | yes | Workflow identifier. |
| `start` | string | yes | Start month in `%Y-%m` format. |
| `end` | string | no | Optional end month in `%Y-%m` format. Span must be at most one year. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extended` | boolean | no | Include documents, pages, and average processing time per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "average_time_per_page": 1,
      "date": "string",
      "num_documents": 1,
      "num_pages": 1,
      "processed_credits": 1,
      "which": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `average_time_per_page` | number |  |
| `date` | string |  |
| `num_documents` | number |  |
| `num_pages` | number |  |
| `processed_credits` | number |  |
| `which` | string |  |

## Native endpoint

Through the native Natif.ai API, this operation is `GET /processing/[:workflowId]/usage/monthly` (base URL `https://api.natif.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-monthly-workflow-usage.md) for the provider-specific parameters and requirements.

