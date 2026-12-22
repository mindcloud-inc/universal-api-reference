# Woodpecker.co: Delete Prospects

Deletes prospects from Woodpecker or removes them from campaigns.

```
POST https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/delete-prospects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Woodpecker.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/delete-prospects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "prospectIds": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/delete-prospects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "prospectIds": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignIds` | string | no | Campaign IDs to remove the prospects from without deleting them globally. Accepts multiple values in one string, delimited by `,`. |
| `prospectIds` | string | yes | Comma-separated Woodpecker prospect IDs to delete. Accepts multiple values in one string, delimited by `,`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Woodpecker.co API returns.

## Native endpoint

Through the native Woodpecker.co API, this operation is `DELETE /rest/v1/prospects` (base URL `https://api.woodpecker.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-prospects.md) for the provider-specific parameters and requirements.

