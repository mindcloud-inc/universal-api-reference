# Pastebin: List Recent Public Pastes

Retrieves recent public pastes from Pastebin.

```
POST https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/list-recent-public-pastes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pastebin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/list-recent-public-pastes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/list-recent-public-pastes/run', {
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
| `resultsLimit` | string | no | Optional number of recent public pastes to return. Pastebin allows up to 250. Default: `50`. |
| `language` | string | no | Optional syntax filter such as php, javascript, or text. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pastebin API returns.

## Native endpoint

Through the native Pastebin API, this operation is `GET https://scrape.pastebin.com/api_scraping.php` (base URL `https://pastebin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recent-public-pastes.md) for the provider-specific parameters and requirements.

