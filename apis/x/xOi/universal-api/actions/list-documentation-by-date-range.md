# XOi: List Documentation by Date Range



```
POST https://connect.mindcloud.co/v2/universal/apps/xOi/actions/list-documentation-by-date-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XOi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xOi/actions/list-documentation-by-date-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateType": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xOi/actions/list-documentation-by-date-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateType": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateType` | string | yes | One of: `0`, `1`. |
| `gte` | date | no |  |
| `lte` | date | no |  |
| `ascending` | boolean | no | Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "choice": {},
      "jobId": "string",
      "note": {},
      "sourceId": "string",
      "tags": [
        "string"
      ],
      "traits": [
        "string"
      ],
      "workflowJobId": "string",
      "workflowName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `choice` | object |  |
| `jobId` | string |  |
| `note` | object |  |
| `sourceId` | string |  |
| `tags` | array<string> |  |
| `traits` | array<string> |  |
| `workflowJobId` | string |  |
| `workflowName` | string |  |

## Native endpoint

Through the native XOi API, this operation is `POST https://gql-jobs-external.xoi.io/graphql` (base URL `https://gql-jobs-external.xoi.io/graphql`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-documentation-by-date-range.md) for the provider-specific parameters and requirements.

