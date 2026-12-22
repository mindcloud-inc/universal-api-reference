# OpenThesaurus: Search Synonyms



```
POST https://connect.mindcloud.co/v2/universal/apps/openThesaurus/actions/search-synonyms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenThesaurus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openThesaurus/actions/search-synonyms/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openThesaurus/actions/search-synonyms/run', {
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
| `q` | string | yes |  |
| `similar` | boolean | no | Default: `false`. |
| `substring` | boolean | no | Default: `false`. |
| `startswith` | boolean | no | Default: `false`. |
| `supersynsets` | boolean | no | Default: `false`. |
| `subsynsets` | boolean | no | Default: `false`. |
| `baseform` | boolean | no | Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "terms": [
        {
          "level": "string",
          "term": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Synset identifier. |
| `terms[].level` | string | Term register or usage level when present. |
| `terms[].term` | string | Synonym term. |

## Native endpoint

Through the native OpenThesaurus API, this operation is `GET /` (base URL `https://www.openthesaurus.de/synonyme/search`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-synonyms.md) for the provider-specific parameters and requirements.

