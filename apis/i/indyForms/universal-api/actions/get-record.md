# IndyForms: Get Record



```
POST https://connect.mindcloud.co/v2/universal/apps/indyForms/actions/get-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IndyForms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/indyForms/actions/get-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/indyForms/actions/get-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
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
| `formId` | string | yes |  |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contributors": [
        {}
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": {},
      "data": {},
      "dueAt": "2026-05-07T12:00:00.000Z",
      "form": {},
      "id": "string",
      "lastEditedAt": "2026-05-07T12:00:00.000Z",
      "submittedAt": "2026-05-07T12:00:00.000Z",
      "submittedBy": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contributors` | array<object> |  |
| `createdAt` | date |  |
| `createdBy` | object |  |
| `data` | object |  |
| `dueAt` | date |  |
| `form` | object |  |
| `id` | string |  |
| `lastEditedAt` | date |  |
| `submittedAt` | date |  |
| `submittedBy` | object |  |

## Native endpoint

Through the native IndyForms API, this operation is `GET /api/public/v2/forms/:formId/records/:id` (base URL `https://api.indyforms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-record.md) for the provider-specific parameters and requirements.

