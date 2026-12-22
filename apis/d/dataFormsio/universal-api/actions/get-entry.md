# DataForms.io: Get Entry

Retrieves an entry from DataForms.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/get-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForms.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/get-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/get-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entryId` | string | yes | The DataForms.io entry identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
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
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.answers[].fieldId` | string |  |
| `data.answers[].label` | string |  |
| `data.answers[].type` | string |  |
| `data.answers[].value` | string |  |
| `data.count` | number |  |
| `data.createdAt` | string |  |
| `data.dataFormId` | string |  |
| `data.id` | string |  |
| `data.submitted` | boolean |  |
| `data.submittedAt` | string |  |
| `data.updatedAt` | string |  |

## Native endpoint

Through the native DataForms.io API, this operation is `GET /entries/{entry_id}` (base URL `https://api.dataforms.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-entry.md) for the provider-specific parameters and requirements.

