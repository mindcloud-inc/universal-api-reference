# AppFollow: List Featured Reviews

Retrieves featured reviews from AppFollow.

```
POST https://connect.mindcloud.co/v2/universal/apps/appFollow/actions/list-featured-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AppFollow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appFollow/actions/list-featured-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "extId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appFollow/actions/list-featured-reviews/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "extId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extId` | string | yes | App external ID. |
| `country` | string | no | Country code. |
| `lang` | string | no | Language code. |
| `customStatus` | string | no | Custom status filter. |
| `from` | string | no | Start date. |
| `to` | string | no | End date. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AppFollow API returns.

## Native endpoint

Through the native AppFollow API, this operation is `GET /api/v2/reviews/featured` (base URL `https://api.appfollow.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-featured-reviews.md) for the provider-specific parameters and requirements.

