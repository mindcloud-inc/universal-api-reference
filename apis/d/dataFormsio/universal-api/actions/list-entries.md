# DataForms.io: List Entries

Retrieves entries from DataForms.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/list-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForms.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/list-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/list-entries/run', {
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
| `limit` | number | no | Limit the number of entries returned. Maximum 50. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "answers": [
            {
              "fieldId": "string",
              "label": "string",
              "type": "string",
              "value": "string"
            }
          ],
          "count": 1,
          "createdAt": "string",
          "dataFormId": "string",
          "id": "string",
          "submitted": true,
          "submittedAt": "string",
          "updatedAt": "string"
        }
      ],
      "meta": {
        "currentPage": 1,
        "lastPage": 1,
        "perPage": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].answers[].fieldId` | string |  |
| `data[].answers[].label` | string |  |
| `data[].answers[].type` | string |  |
| `data[].answers[].value` | string |  |
| `data[].count` | number |  |
| `data[].createdAt` | string |  |
| `data[].dataFormId` | string |  |
| `data[].id` | string |  |
| `data[].submitted` | boolean |  |
| `data[].submittedAt` | string |  |
| `data[].updatedAt` | string |  |
| `meta.currentPage` | number |  |
| `meta.lastPage` | number |  |
| `meta.perPage` | number |  |
| `meta.total` | number |  |

## Native endpoint

Through the native DataForms.io API, this operation is `GET /entries` (base URL `https://api.dataforms.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entries.md) for the provider-specific parameters and requirements.

