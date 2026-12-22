# Picky Assist: Sending Static Document with Dynamic Message



```
POST https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/sending-static-document-with-dynamic-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picky Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/sending-static-document-with-dynamic-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "application": "string",
    "template_id": "string",
    "template_header": "string",
    "globalmedia": "string",
    "data[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/sending-static-document-with-dynamic-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "application": "string",
      "template_id": "string",
      "template_header": "string",
      "globalmedia": "string",
      "data[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `application` | string | yes |  |
| `template_id` | string | yes |  |
| `template_header` | string | yes |  |
| `globalmedia` | string | yes |  |
| `data[]` | array<object> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "credit": "string",
          "msg_id": "string",
          "number": "string"
        }
      ],
      "message": "string",
      "push_id": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].credit` | string |  |
| `data[].msg_id` | string |  |
| `data[].number` | string |  |
| `message` | string |  |
| `push_id` | string |  |
| `status` | number |  |

## Native endpoint

Through the native Picky Assist API, this operation is `POST /push` (base URL `https://app.pickyassist.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/sending-static-document-with-dynamic-message.md) for the provider-specific parameters and requirements.

