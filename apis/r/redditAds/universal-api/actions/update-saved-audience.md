# Reddit Ads: Update Saved Audience

Updates a saved audience in Reddit Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/redditAds/actions/update-saved-audience/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reddit Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redditAds/actions/update-saved-audience/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "savedAudienceId": "string",
    "data": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redditAds/actions/update-saved-audience/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "savedAudienceId": "string",
      "data": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `savedAudienceId` | string | yes | Reddit Ads saved audience identifier. |
| `data` | object | yes | JSON request body from the Reddit Ads API spec. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Saved audience identifier. |
| `name` | string | Saved audience name. |
| `status` | string | Saved audience status. |

## Native endpoint

Through the native Reddit Ads API, this operation is `PATCH /saved_audiences/{saved_audience_id}` (base URL `https://ads-api.reddit.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-saved-audience.md) for the provider-specific parameters and requirements.

