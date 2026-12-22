# Skribble Sign: Create Send-To

Creates a new Send-To request in Skribble Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/create-send-to/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skribble Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/create-send-to/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/create-send-to/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | no | The Send-To title. |
| `content` | string | yes | The base64 encoded PDF content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access_code": "string",
      "id": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_code` | string | Access code required for follow-up Send-To calls. |
| `id` | string | Send-To object ID. |
| `url` | string | Recipient URL. |

## Native endpoint

Through the native Skribble Sign API, this operation is `POST /v2/sendto` (base URL `https://api.skribble.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-send-to.md) for the provider-specific parameters and requirements.

