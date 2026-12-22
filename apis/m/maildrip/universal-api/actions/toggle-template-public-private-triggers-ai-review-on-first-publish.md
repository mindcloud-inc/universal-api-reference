# Maildrip: Toggle template public/private (triggers AI review on first publish)



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/toggle-template-public-private-triggers-ai-review-on-first-publish/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/toggle-template-public-private-triggers-ai-review-on-first-publish/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/toggle-template-public-private-triggers-ai-review-on-first-publish/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes |  |
| `isPublic` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Visibility updated |

## Native endpoint

Through the native Maildrip API, this operation is `PATCH /api/v1/templates/{templateId}/visibility` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/toggle-template-public-private-triggers-ai-review-on-first-publish.md) for the provider-specific parameters and requirements.

