# Modusign: Get Template Embedded View URL

Retrieves an embedded template view URL from Modusign.

```
POST https://connect.mindcloud.co/v2/universal/apps/modusign/actions/get-template-embedded-view-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Modusign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modusign/actions/get-template-embedded-view-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modusign/actions/get-template-embedded-view-url/run', {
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
| `templateId` | string | yes | The Modusign template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "embeddedUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `embeddedUrl` | string | The embedded template edit URL. |

## Native endpoint

Through the native Modusign API, this operation is `GET /templates/:templateId/embedded-view` (base URL `https://api.modusign.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-embedded-view-url.md) for the provider-specific parameters and requirements.

