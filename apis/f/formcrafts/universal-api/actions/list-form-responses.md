# Formcrafts: List Form Responses

Retrieves responses for a form from Formcrafts.

```
POST https://connect.mindcloud.co/v2/universal/apps/formcrafts/actions/list-form-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formcrafts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formcrafts/actions/list-form-responses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formcrafts/actions/list-form-responses/run', {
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
| `id` | string | yes | The Formcrafts form ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `before` | string | no | Return records created before this timestamp or resource marker, as supported by Formcrafts. Example: `2026-03-01T00:00:00Z`. |
| `after` | string | no | Return records created after this timestamp or resource marker, as supported by Formcrafts. Example: `2026-03-15T00:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "response": [
        {}
      ],
      "test": true,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "visitor": {},
      "workflows": [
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
| `createdAt` | date |  |
| `id` | number |  |
| `response` | array<object> |  |
| `test` | boolean |  |
| `updatedAt` | date |  |
| `visitor` | object |  |
| `workflows` | array<object> |  |

## Native endpoint

Through the native Formcrafts API, this operation is `GET /forms/:id/responses` (base URL `https://api.formcrafts.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-responses.md) for the provider-specific parameters and requirements.

