# Picnie: Get Template

Retrieves a template and its fields from Picnie.

```
POST https://connect.mindcloud.co/v2/universal/apps/picnie/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picnie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picnie/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "2075"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/picnie/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "2075"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | Picnie template identifier. Default: `2075`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completeObject": {
        "details": [
          {
            "imageUrl": "https://example.com",
            "name": "Ava Chen"
          }
        ],
        "name": "Ava Chen",
        "type": "string"
      },
      "error": true,
      "message": "string",
      "userObject": {
        "details": [
          {
            "imageUrl": "https://example.com",
            "name": "Ava Chen"
          }
        ],
        "templateId": 1,
        "templateName": "Ava Chen",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completeObject.details[].imageUrl` | string |  |
| `completeObject.details[].name` | string |  |
| `completeObject.name` | string |  |
| `completeObject.type` | string |  |
| `error` | boolean |  |
| `message` | string |  |
| `userObject.details[].imageUrl` | string |  |
| `userObject.details[].name` | string |  |
| `userObject.templateId` | number |  |
| `userObject.templateName` | string |  |
| `userObject.type` | string |  |

## Native endpoint

Through the native Picnie API, this operation is `POST /get-template` (base URL `https://picnie.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

