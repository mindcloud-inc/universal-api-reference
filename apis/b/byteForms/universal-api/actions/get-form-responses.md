# ByteForms: Get Form Responses

Retrieves responses for a ByteForms form by form ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/byteForms/actions/get-form-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ByteForms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/byteForms/actions/get-form-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/byteForms/actions/get-form-responses/run', {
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
| `after` | string | no |  |
| `before` | string | no |  |
| `formId` | string | no |  |
| `limit` | string | no |  |
| `order` | string | no |  |
| `query` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "cursor": {},
      "data": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `cursor` | object |  |
| `data` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native ByteForms API, this operation is `GET /api/form/responses/:formId` (base URL `https://api.forms.bytesuite.io/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-responses.md) for the provider-specific parameters and requirements.

