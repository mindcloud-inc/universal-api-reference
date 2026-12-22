# Google Forms: List Form Responses

Retrieves form responses from Google Forms.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/list-form-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Forms `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/list-form-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "1FAIpQLSdExampleFormId"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/list-form-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "1FAIpQLSdExampleFormId"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The form identifier to list responses from. Example: `1FAIpQLSdExampleFormId`. |
| `submittedAfter` | string | no | Return responses submitted after this RFC3339 UTC timestamp, for example 2026-05-01T00:00:00Z. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `submittedAtOrAfter` | string | no | Return responses submitted at or after this RFC3339 UTC timestamp. |
| `filter` | string | no | Raw Google Forms response filter. Currently supports timestamp > N or timestamp >= N. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextPageToken": "string",
      "responses": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPageToken` | string |  |
| `responses` | array<object> |  |

## Native endpoint

Through the native Google Forms API, this operation is `GET /:formId/responses` (base URL `https://forms.googleapis.com/v1/forms`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-form-responses.md) for the provider-specific parameters and requirements.

