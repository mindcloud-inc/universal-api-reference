# Woodpecker.co: List Campaign Prospects

Retrieves prospects from a Woodpecker campaign.

```
POST https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/list-campaign-prospects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Woodpecker.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/list-campaign-prospects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignIds": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/list-campaign-prospects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignIds": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignIds` | string | yes | Comma-separated Woodpecker campaign IDs. Accepts multiple values in one string, delimited by `,`. |
| `page` | number | no | Page number. |
| `perPage` | number | no | Number of prospects per page. |
| `sort` | string | no | Woodpecker sort expression. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Woodpecker.co API returns.

## Native endpoint

Through the native Woodpecker.co API, this operation is `GET /rest/v1/prospects` (base URL `https://api.woodpecker.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaign-prospects.md) for the provider-specific parameters and requirements.

