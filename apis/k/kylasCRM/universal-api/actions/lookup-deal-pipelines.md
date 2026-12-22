# Kylas CRM: Lookup Deal Pipelines



```
POST https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/lookup-deal-pipelines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kylas CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/lookup-deal-pipelines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/lookup-deal-pipelines/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | no | Lookup query such as name:Pipeline. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        "string"
      ],
      "first": true,
      "last": true,
      "metaData": {},
      "number": 1,
      "numberOfElements": 1,
      "size": 1,
      "sort": [
        "string"
      ],
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | array | Pipeline lookup results. |
| `first` | boolean | Whether this is the first page. |
| `last` | boolean | Whether this is the last page. |
| `metaData` | object | Additional metadata for pipeline lookup results. |
| `number` | number | Current page number. |
| `numberOfElements` | number | Number of pipelines returned in this page. |
| `size` | number | Page size. |
| `sort` | array | Sort metadata for the page. |
| `totalElements` | number | Total number of matching pipelines. |
| `totalPages` | number | Total number of pages available. |

## Native endpoint

Through the native Kylas CRM API, this operation is `GET /pipelines/lookup?entityType=DEAL` (base URL `https://api.kylas.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-deal-pipelines.md) for the provider-specific parameters and requirements.

