# iubenda: Get Subject

Retrieves a subject from iubenda.

```
POST https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-subject/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iubenda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-subject/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subjectId": "bd86b950-af4b-4a4f-9792-1690c18d42f1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-subject/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subjectId": "bd86b950-af4b-4a4f-9792-1690c18d42f1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subjectId` | string | yes | Unique identifier of the subject Example: `bd86b950-af4b-4a4f-9792-1690c18d42f1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "first_name": "Ava",
      "full_name": "Ava Chen",
      "id": "string",
      "last_name": "Chen",
      "owner_id": "string",
      "phones": [
        "string"
      ],
      "preferences": {},
      "timestamp": "string",
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `first_name` | string |  |
| `full_name` | string |  |
| `id` | string |  |
| `last_name` | string |  |
| `owner_id` | string |  |
| `phones` | array |  |
| `preferences` | object |  |
| `timestamp` | string |  |
| `verified` | boolean |  |

## Native endpoint

Through the native iubenda API, this operation is `GET /subjects/:id` (base URL `https://consent.iubenda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subject.md) for the provider-specific parameters and requirements.

