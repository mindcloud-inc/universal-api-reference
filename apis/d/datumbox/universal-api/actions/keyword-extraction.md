# Datumbox: Keyword Extraction

Extracts keywords from a document in Datumbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/keyword-extraction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datumbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/keyword-extraction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Enter the text to analyze for keyword extraction.",
    "n": "Enter the maximum n-gram size to extract, such as 2 or 3."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/keyword-extraction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Enter the text to analyze for keyword extraction.",
      "n": "Enter the maximum n-gram size to extract, such as 2 or 3."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The clear text to analyze for keyword extraction. Example: `Enter the text to analyze for keyword extraction.`. |
| `n` | number | yes | The maximum keyword-combination size to extract. Example: `Enter the maximum n-gram size to extract, such as 2 or 3.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {},
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object | Keyword groups keyed by n-gram size with occurrence counts. |
| `status` | number | Datumbox success flag for the operation. |

## Native endpoint

Through the native Datumbox API, this operation is `POST /KeywordExtraction.json` (base URL `http://api.datumbox.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/keyword-extraction.md) for the provider-specific parameters and requirements.

