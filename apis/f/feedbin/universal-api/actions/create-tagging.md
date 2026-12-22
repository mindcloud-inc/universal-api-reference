# Feedbin: Create Tagging

Creates a new tagging in Feedbin.

```
POST https://connect.mindcloud.co/v2/universal/apps/feedbin/actions/create-tagging/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feedbin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feedbin/actions/create-tagging/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feedId": 1,
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feedbin/actions/create-tagging/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feedId": 1,
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `feedId` | number | yes | Feedbin feed ID to tag. |
| `name` | string | yes | Tag name to apply to the feed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "feed_id": 1,
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `feed_id` | number |  |
| `id` | number |  |
| `name` | string |  |

## Native endpoint

Through the native Feedbin API, this operation is `POST taggings.json` (base URL `https://api.feedbin.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-tagging.md) for the provider-specific parameters and requirements.

