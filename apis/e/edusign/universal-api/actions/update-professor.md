# Edusign: Update Professor

Updates an existing professor in Edusign.

```
POST https://connect.mindcloud.co/v2/universal/apps/edusign/actions/update-professor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Edusign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edusign/actions/update-professor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "professor": {},
    "professor.id": "string",
    "professor.firstname": "Ava",
    "professor.lastname": "Chen",
    "professor.email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edusign/actions/update-professor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "professor": {},
      "professor.id": "string",
      "professor.firstname": "Ava",
      "professor.lastname": "Chen",
      "professor.email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `professor` | object | yes |  |
| `professor.id` | string | yes | ID of the professor |
| `professor.firstname` | string | yes | Firstname of the professor |
| `professor.lastname` | string | yes | Lastname of the professor |
| `professor.email` | string | yes | Email of the professor |
| `professor.speciality` | string | no | Speciality of the professor |
| `professor.apiId` | string | no | API ID of the professor |
| `professor.apiType` | string | no | API type of the professor |
| `professor.phone` | string | no | Phone of the professor |
| `professor.pin` | string | no | Pin of the professor |
| `professor.hidden` | string | no | Hidden of the professor |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `professor.tags[]` | array<string> | no |  |
| `professor.tags[]` | array<string> | no |  |
| `professor.variables[]` | array<object> | no |  |
| `professor.variables[]` | array<object> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {
        "result": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object |  |
| `result.result` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Edusign API, this operation is `PATCH /v1/professor/` (base URL `https://ext.edusign.fr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-professor.md) for the provider-specific parameters and requirements.

