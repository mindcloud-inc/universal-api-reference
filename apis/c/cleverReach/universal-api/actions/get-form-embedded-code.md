# CleverReach: Get Form Embedded Code

Retrieves deprecated embedded form code from CleverReach.

```
POST https://connect.mindcloud.co/v2/universal/apps/cleverReach/actions/get-form-embedded-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CleverReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cleverReach/actions/get-form-embedded-code/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cleverReach/actions/get-form-embedded-code/run', {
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
| `id` | string | yes | id. |
| `badget` | boolean | no | Enable Badget (Disable only for non free plans) (default: false). |
| `embedded` | boolean | no | Embedded (default: false). |
| `js` | boolean | no | Embedded JS (default: true). Default: `true`. |
| `css` | boolean | no | Embedded CSS (default: true). Default: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CleverReach API returns.

## Native endpoint

Through the native CleverReach API, this operation is `GET /v3/forms.json/:id/code` (base URL `https://rest.cleverreach.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-embedded-code.md) for the provider-specific parameters and requirements.

