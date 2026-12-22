# Kadoa: Get Workflow Data



```
POST https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/get-workflow-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kadoa `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/get-workflow-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/get-workflow-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowId` | string | yes | Workflow ID |
| `format` | list | no | Response format: json or csv One of: `csv`, `json`. Default: `json`. |
| `page` | number | no | Page number Default: `1`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `runId` | string | no | Specific run ID |
| `rowIds` | string | no | Filter output to specific row IDs. |
| `includeAnomalies` | boolean | no | Include anomalies in response. |
| `gzip` | boolean | no | Return gzip-compressed payload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "executedAt": "2026-05-07T12:00:00.000Z",
      "pagination": {
        "limit": 1,
        "page": 1,
        "totalCount": 1,
        "totalPages": 1
      },
      "runId": "string",
      "workflowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Extracted workflow rows. |
| `executedAt` | date | Run execution timestamp when available. |
| `pagination.limit` | number | Requested page size. |
| `pagination.page` | number | Current page number. |
| `pagination.totalCount` | number | Total rows available. |
| `pagination.totalPages` | number | Total pages. |
| `runId` | string | Workflow run identifier when available. |
| `workflowId` | string | Workflow identifier. |

## Native endpoint

Through the native Kadoa API, this operation is `GET /v4/workflows/:workflowId/data` (base URL `https://api.kadoa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-data.md) for the provider-specific parameters and requirements.

