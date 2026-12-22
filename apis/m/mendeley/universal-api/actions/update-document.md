# Mendeley: Update Document



```
POST https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/update-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendeley `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/update-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "2531dfc9-90cd-3136-8001-abadb5929161",
    "title": "Codex Stage3 Updated Document"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/update-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "2531dfc9-90cd-3136-8001-abadb5929161",
      "title": "Codex Stage3 Updated Document"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Identifier of the document. Example: `2531dfc9-90cd-3136-8001-abadb5929161`. |
| `title` | string | yes | Updated document title. Example: `Codex Stage3 Updated Document`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Mendeley API returns.

## Native endpoint

Through the native Mendeley API, this operation is `PATCH /documents/:id` (base URL `https://api.mendeley.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-document.md) for the provider-specific parameters and requirements.

