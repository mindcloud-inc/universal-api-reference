# Discourse: Update Topic

Updates an existing topic in Discourse.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/update-topic/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/update-topic/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/update-topic/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Topic id. |
| `topic.category_id` | number | no | Updated category id for the topic. |
| `topic.title` | string | no | Updated topic title. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "basic_topic": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `basic_topic` | object |  |

## Native endpoint

Through the native Discourse API, this operation is `PUT /t/-/:id.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-topic.md) for the provider-specific parameters and requirements.

