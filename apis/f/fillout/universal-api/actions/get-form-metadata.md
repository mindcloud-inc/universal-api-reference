# Fillout: Get Form Metadata

Retrieves form metadata from Fillout.

```
POST https://connect.mindcloud.co/v2/universal/apps/fillout/actions/get-form-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fillout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fillout/actions/get-form-metadata/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fillout/actions/get-form-metadata/run', {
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
| `formId` | string | yes | The public identifier of the form. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calculations": [
        {}
      ],
      "documents": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "payments": [
        {}
      ],
      "questions": [
        {}
      ],
      "scheduling": [
        {}
      ],
      "tags": [
        "string"
      ],
      "urlParameters": [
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
| `calculations` | array<object> |  |
| `documents` | array<object> |  |
| `id` | string |  |
| `name` | string |  |
| `payments` | array<object> |  |
| `questions` | array<object> |  |
| `scheduling` | array<object> |  |
| `tags` | array<string> |  |
| `urlParameters` | array<object> |  |

## Native endpoint

Through the native Fillout API, this operation is `GET /forms/:formId` (base URL `https://api.fillout.com/v1/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-metadata.md) for the provider-specific parameters and requirements.

