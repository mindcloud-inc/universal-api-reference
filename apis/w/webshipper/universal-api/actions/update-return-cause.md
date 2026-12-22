# Webshipper: Update Return Cause

Updates a return cause in Webshipper.

```
POST https://connect.mindcloud.co/v2/universal/apps/webshipper/actions/update-return-cause/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webshipper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webshipper/actions/update-return-cause/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data.type": "return_causes"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webshipper/actions/update-return-cause/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data.type": "return_causes"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data.attributes.description` | string | no | Updated return cause description. |
| `data.attributes.limitRefundMethods` | string | no | Whether refund methods should be limited. |
| `data.attributes.name` | string | no | Updated return cause name. |
| `data.attributes.requireComment` | string | no | Whether a comment is required for this return cause. |
| `data.attributes.supportImageRequired` | string | no | Whether a support image is required. |
| `data.id` | string | no | Repeat the ID value for the JSON:API request body. |
| `id` | string | no | The return cause ID. |
| `data.type` | string | yes | Use the default value `return_causes`. Default: `return_causes`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "limit_refund_methods": true,
      "name": "Ava Chen",
      "require_comment": true,
      "support_image_required": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | string |  |
| `limit_refund_methods` | boolean |  |
| `name` | string |  |
| `require_comment` | boolean |  |
| `support_image_required` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Webshipper API, this operation is `PATCH /return_causes/:id` (base URL `https://{{credentials.accountName}}.api.webshipper.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-return-cause.md) for the provider-specific parameters and requirements.

