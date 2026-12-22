# Moderation API: Analyze Object

Submits an object to Moderation API for analysis.

```
POST https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/analyze-object/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moderation API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/analyze-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "value": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/analyze-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "value": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `value` | object | yes | The object you want to analyze. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentId` | string | no | The unique ID of the content in your database. |
| `channelKey` | string | no | The key of the channel. |
| `doNotStore` | boolean | no | Do not store the content. The content won't enter the review queue |
| `authorId` | string | no | The author of the content. |
| `contextId` | string | no | For example the ID of a chat room or a post |
| `metadata` | object | no | Any metadata you want to store with the content |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "contentId": "string",
      "data_found": true,
      "entities": [
        "string"
      ],
      "fields": [
        {}
      ],
      "flagged": true,
      "labels": [
        "string"
      ],
      "request": {},
      "status": "string",
      "unicode_spoofing": true,
      "wordlists": [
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
| `author` | string |  |
| `contentId` | string |  |
| `data_found` | boolean |  |
| `entities` | array |  |
| `fields` | array<object> |  |
| `flagged` | boolean |  |
| `labels` | array |  |
| `request` | object |  |
| `status` | string |  |
| `unicode_spoofing` | boolean |  |
| `wordlists` | array |  |

## Native endpoint

Through the native Moderation API API, this operation is `POST /moderate/object` (base URL `https://api.moderationapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-object.md) for the provider-specific parameters and requirements.

