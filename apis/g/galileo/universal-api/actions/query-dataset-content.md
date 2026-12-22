# Galileo: Query Dataset Content

Finds content in a Galileo dataset by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/galileo/actions/query-dataset-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Galileo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/galileo/actions/query-dataset-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/galileo/actions/query-dataset-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datasetId` | string | yes | Galileo dataset UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "columnNames": [
        "Ava Chen"
      ],
      "limit": 1,
      "nextStartingToken": 1,
      "paginated": true,
      "rows": [
        {
          "index": 1,
          "metadata": {},
          "rowId": "string",
          "values": [
            "string"
          ],
          "valuesDict": {}
        }
      ],
      "startingToken": 1,
      "warningMessage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `columnNames` | array<string> |  |
| `limit` | number |  |
| `nextStartingToken` | number |  |
| `paginated` | boolean |  |
| `rows` | array<object> |  |
| `rows[].index` | number |  |
| `rows[].metadata` | object |  |
| `rows[].rowId` | string |  |
| `rows[].values` | array<string> |  |
| `rows[].valuesDict` | object |  |
| `startingToken` | number |  |
| `warningMessage` | string |  |

## Native endpoint

Through the native Galileo API, this operation is `POST /v2/datasets/:dataset_id/content/query` (base URL `https://api.galileo.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-dataset-content.md) for the provider-specific parameters and requirements.

