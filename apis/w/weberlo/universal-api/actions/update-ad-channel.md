# Weberlo: Update Ad Channel

Updates an ad channel in Weberlo.

```
POST https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/update-ad-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weberlo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/update-ad-channel/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/update-ad-channel/run', {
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
| `id` | string | yes | Ad channel ID. |
| `name` | string | no | Updated ad channel name. Example: `Updated Ad Channel`. |
| `icon` | string | no | Updated ad channel icon URL. Example: `https://example.com/ad-channel-updated.png`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Weberlo API returns.

## Native endpoint

Through the native Weberlo API, this operation is `PATCH /channel-ad/:id` (base URL `https://connect.weberlo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-ad-channel.md) for the provider-specific parameters and requirements.

