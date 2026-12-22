# Dandelion: Compare HTML Similarity via HTTP POST

Retrieves HTML similarity from Dandelion via HTTP POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/compare-html-similarity-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dandelion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/compare-html-similarity-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "html1": "string",
    "html2": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/compare-html-similarity-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "html1": "string",
      "html2": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `html1` | string | yes | First HTML document to compare. |
| `html2` | string | yes | Second HTML document to compare. |
| `lang` | string | no | Language code or auto-detect. |
| `bow` | string | no | Fallback strategy: never, both_empty, one_empty, or always. |
| `nex.minConfidence` | number | no | Optional prefixed Entity Extraction parameter. |
| `nex.topEntities` | number | no | Optional prefixed Entity Extraction parameter. |
| `nex.include` | string | no | Optional prefixed Entity Extraction include values as a comma-separated list. |
| `nex.extraTypes` | string | no | Optional prefixed Entity Extraction extra types as a comma-separated list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lang": "string",
      "langConfidence": 1,
      "similarity": 1,
      "text1": "string",
      "text2": "string",
      "time": 1,
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lang` | string |  |
| `langConfidence` | number |  |
| `similarity` | number |  |
| `text1` | string |  |
| `text2` | string |  |
| `time` | number |  |
| `timestamp` | string |  |

## Native endpoint

Through the native Dandelion API, this operation is `POST /datatxt/sim/v1` (base URL `https://api.dandelion.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-html-similarity-post.md) for the provider-specific parameters and requirements.

