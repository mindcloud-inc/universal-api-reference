# Wafrow: Get Variant Image

Retrieves a rendered variant image from Wafrow.

```
POST https://connect.mindcloud.co/v2/universal/apps/wafrow/actions/get-variant-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wafrow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wafrow/actions/get-variant-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string",
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wafrow/actions/get-variant-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string",
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | The Wafrow template UUID to render from the saved variant. |
| `campaignId` | string | yes | The saved Wafrow campaign preset UUID returned by Save Variant. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Wafrow API returns.

## Native endpoint

Through the native Wafrow API, this operation is `GET /i/:template_id/:campaign_id` (base URL `https://wafrow.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-variant-image.md) for the provider-specific parameters and requirements.

