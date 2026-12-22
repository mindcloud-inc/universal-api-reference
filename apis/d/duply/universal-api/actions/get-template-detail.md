# Duply: Get Template Detail

Retrieves details for a Duply template.

```
POST https://connect.mindcloud.co/v2/universal/apps/duply/actions/get-template-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Duply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/duply/actions/get-template-detail/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/duply/actions/get-template-detail/run', {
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
| `templateId` | string | yes | The ID of the template to fetch. |
| `variantName` | string | no | Optional template variant name. Defaults to the oldest variant when omitted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": {
        "height": 1,
        "variantName": "Ava Chen",
        "width": 1
      },
      "created": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content.height` | number |  |
| `content.variantName` | string |  |
| `content.width` | number |  |
| `created` | date |  |
| `id` | string |  |
| `name` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Duply API, this operation is `GET /template/:templateId` (base URL `https://gen.duply.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-detail.md) for the provider-specific parameters and requirements.

