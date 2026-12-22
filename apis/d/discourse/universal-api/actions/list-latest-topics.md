# Discourse: List Latest Topics

Retrieves the latest topics from Discourse.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-latest-topics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-latest-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-latest-topics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ascending` | string | no | Set to true to sort ascending. |
| `order` | string | no | Sort order for latest topics, such as default, created, or activity. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "flair_groups": [
        {}
      ],
      "primary_groups": [
        {}
      ],
      "topic_list": {},
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `flair_groups` | array<object> | Flair groups referenced by the latest topics response. |
| `primary_groups` | array<object> | Primary groups referenced by the latest topics response. |
| `topic_list` | object | Container with pagination metadata and the list of latest topics. |
| `users` | array<object> | Users referenced in the latest topics response, including poster metadata. |

## Native endpoint

Through the native Discourse API, this operation is `GET /latest.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-latest-topics.md) for the provider-specific parameters and requirements.

