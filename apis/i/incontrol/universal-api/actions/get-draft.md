# Incontrol: Get Draft

Retrieves details for a draft from Incontrol.

```
POST https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/get-draft/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Incontrol `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/get-draft/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/get-draft/run', {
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
| `id` | string | yes | The draft ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "createdLocal": "2026-05-07T12:00:00.000Z",
      "form": {},
      "id": "string",
      "incomplete": true,
      "loginLink": "https://example.com",
      "name": "Ava Chen",
      "reference": "string",
      "revision": true,
      "shared": "string",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `createdLocal` | date |  |
| `form` | object |  |
| `id` | string |  |
| `incomplete` | boolean |  |
| `loginLink` | string |  |
| `name` | string |  |
| `reference` | string |  |
| `revision` | boolean |  |
| `shared` | string |  |
| `user` | object |  |

## Native endpoint

Through the native Incontrol API, this operation is `GET /api/v1/draft/{{id}}` (base URL `https://portal.incontrol.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-draft.md) for the provider-specific parameters and requirements.

