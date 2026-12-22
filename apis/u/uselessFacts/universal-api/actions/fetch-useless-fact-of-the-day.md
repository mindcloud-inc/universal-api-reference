# Useless Facts: Fetch Useless Fact of the Day



```
POST https://connect.mindcloud.co/v2/universal/apps/uselessFacts/actions/fetch-useless-fact-of-the-day/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Useless Facts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uselessFacts/actions/fetch-useless-fact-of-the-day/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uselessFacts/actions/fetch-useless-fact-of-the-day/run', {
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
| `language` | list<string> | no | Optional fact language. The provider documents English (en) and German (de). One of: `de`, `en`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "language": "string",
      "permalink": "https://example.com",
      "source": "string",
      "source_url": "https://example.com",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Provider fact identifier. |
| `language` | string | Language code of the returned fact. |
| `permalink` | string | Provider permalink for the returned fact. |
| `source` | string | Provider-supplied fact source. |
| `source_url` | string | Provider-supplied source URL. |
| `text` | string | Useless fact text. |

## Native endpoint

Through the native Useless Facts API, this operation is `GET /api/v2/facts/today` (base URL `https://uselessfacts.jsph.pl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-useless-fact-of-the-day.md) for the provider-specific parameters and requirements.

