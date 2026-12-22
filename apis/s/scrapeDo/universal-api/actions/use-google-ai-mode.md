# Scrape do: Use Google AI mode

Retrieves Google AI Mode results with Scrape do.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/use-google-ai-mode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape do `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/use-google-ai-mode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/use-google-ai-mode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | The Google AI mode query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "references": [
        {}
      ],
      "search_parameters": {},
      "shopping_results": [
        {}
      ],
      "text_blocks": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `references` | array<object> | Referenced source entries. |
| `search_parameters` | object | Echo of AI mode request parameters. |
| `shopping_results` | array<object> | Shopping result entries when relevant. |
| `text_blocks` | array<object> | AI-generated content blocks. |

## Native endpoint

Through the native Scrape do API, this operation is `GET /plugin/google/search/ai-mode` (base URL `https://api.scrape.do`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/use-google-ai-mode.md) for the provider-specific parameters and requirements.

