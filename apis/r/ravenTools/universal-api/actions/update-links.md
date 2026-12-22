# Raven Tools: Update Links

Updates existing links in Raven Tools.

```
POST https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/update-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raven Tools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/update-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "link": "JSON array of Raven link objects with link id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/update-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "link": "JSON array of Raven link objects with link id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | no | Optional domain if omitted from each link record. Example: `mindcloud.co`. |
| `link` | string | yes | JSON-encoded string representing one or more Raven link records to update. Default: `[{"tags":"single,updated","link id":"31311493","link text":"Single Raven Link Updated"}]`. Example: `JSON array of Raven link objects with link id`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Raven Tools API returns.

## Native endpoint

Through the native Raven Tools API, this operation is `GET /api` (base URL `https://api.raventools.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-links.md) for the provider-specific parameters and requirements.

