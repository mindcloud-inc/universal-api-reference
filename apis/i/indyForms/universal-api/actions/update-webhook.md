# IndyForms: Update Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/indyForms/actions/update-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IndyForms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/indyForms/actions/update-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/indyForms/actions/update-webhook/run', {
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
| `id` | string | yes |  |
| `name` | string | no |  |
| `description` | string | no |  |
| `endpointAddress` | string | no |  |
| `raisedFor[]` | array<string> | no |  |
| `isActive` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "endpointAddress": "string",
      "id": "string",
      "isActive": true,
      "name": "Ava Chen",
      "raisedFor": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `endpointAddress` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `name` | string |  |
| `raisedFor` | array<string> |  |

## Native endpoint

Through the native IndyForms API, this operation is `PUT /api/public/v2/webhooks` (base URL `https://api.indyforms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhook.md) for the provider-specific parameters and requirements.

