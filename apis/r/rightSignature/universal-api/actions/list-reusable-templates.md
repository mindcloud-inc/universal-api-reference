# RightSignature: List Reusable Templates

Retrieves reusable templates from your RightSignature account.

```
POST https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/list-reusable-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RightSignature `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/list-reusable-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/list-reusable-templates/run', {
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
| `search` | string | no | A search token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {},
      "reusableTemplates": [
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
| `meta` | object |  |
| `reusableTemplates` | array<string> |  |

## Native endpoint

Through the native RightSignature API, this operation is `GET /reusable_templates` (base URL `https://api.rightsignature.com/public/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reusable-templates.md) for the provider-specific parameters and requirements.

