# 1minAI: Research keywords

Finds keyword ideas and metrics in 1minAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/minAI/actions/keyword-research/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1minAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minAI/actions/keyword-research/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "researchType": "KEYWORD_STATISTICS"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minAI/actions/keyword-research/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "researchType": "KEYWORD_STATISTICS"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `researchType` | list | yes | One of: `Generate keywords`, `Keyword + statistics`, `Statistics`. Default: `KEYWORD_STATISTICS`. |
| `prompt` | string | no | Example: `digital marketing`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `numberOfWord` | number | no |  |
| `keywordList` | string | no | Example: `digital marketing, SEO, content marketing`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiRecord": {},
      "temporaryUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiRecord` | object |  |
| `temporaryUrl` | string |  |

## Native endpoint

Through the native 1minAI API, this operation is `POST /api/features` (base URL `https://api.1min.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/keyword-research.md) for the provider-specific parameters and requirements.

