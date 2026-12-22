# Lasso X: List Reporting Batch Items

Retrieves items for a reporting batch from Lasso X.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reporting-batch-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reporting-batch-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reporting-batch-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Reporting batch ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | no | Filter batch items by status, e.g. Completed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "continuationToken": "string",
      "results": [
        {
          "batchId": "string",
          "createdOn": "2026-05-07T12:00:00.000Z",
          "cvr": 1,
          "format": "string",
          "id": "string",
          "internalCustomerId": 1,
          "name": "Ava Chen",
          "pdfurl": "https://example.com",
          "printType": "string",
          "status": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `continuationToken` | string |  |
| `results[].batchId` | string |  |
| `results[].createdOn` | date |  |
| `results[].cvr` | number |  |
| `results[].format` | string |  |
| `results[].id` | string |  |
| `results[].internalCustomerId` | number |  |
| `results[].name` | string |  |
| `results[].pdfurl` | string |  |
| `results[].printType` | string |  |
| `results[].status` | string |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /apps/reporting/batches/:id/items` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reporting-batch-items.md) for the provider-specific parameters and requirements.

