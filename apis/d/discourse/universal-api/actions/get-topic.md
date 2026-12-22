# Discourse: Get Topic

Retrieves a single topic from Discourse.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-topic/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-topic/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-topic/run', {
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
| `id` | string | yes | Numeric Discourse topic ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": {},
      "fancy_title": "string",
      "id": 1,
      "post_stream": {},
      "slug": "string",
      "suggested_topics": [
        {}
      ],
      "tags": [
        "string"
      ],
      "timeline_lookup": [
        [
          "string"
        ]
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | object |  |
| `fancy_title` | string |  |
| `id` | number |  |
| `post_stream` | object |  |
| `slug` | string |  |
| `suggested_topics` | array<object> |  |
| `tags` | array<string> |  |
| `timeline_lookup` | array<array> |  |
| `title` | string |  |

## Native endpoint

Through the native Discourse API, this operation is `GET /t/:id.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-topic.md) for the provider-specific parameters and requirements.

