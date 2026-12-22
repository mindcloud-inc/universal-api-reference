# Rowform: Get Form Responses

Retrieves form responses from Rowform.

```
POST https://connect.mindcloud.co/v2/universal/apps/rowform/actions/get-form-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rowform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rowform/actions/get-form-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rowform/actions/get-form-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The Rowform form id to fetch responses for. |
| `limit` | number | no | Maximum number of responses to return. Rowform defaults to 25 and allows up to 100. Default: `25`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answers": [
        {}
      ],
      "form_id": "string",
      "form_title": "string",
      "id": "string",
      "raw_answers": {},
      "respondent_email": "ava@example.com",
      "submitted_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answers` | array<object> |  |
| `form_id` | string |  |
| `form_title` | string |  |
| `id` | string |  |
| `raw_answers` | object |  |
| `respondent_email` | string |  |
| `submitted_at` | date |  |

## Native endpoint

Through the native Rowform API, this operation is `GET /api/zapier/responses` (base URL `https://app.rowform.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-responses.md) for the provider-specific parameters and requirements.

