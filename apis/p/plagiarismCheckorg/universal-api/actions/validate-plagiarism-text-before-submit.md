# PlagiarismCheck.org: Validate Plagiarism Text Before Submit



```
POST https://connect.mindcloud.co/v2/universal/apps/plagiarismCheckorg/actions/validate-plagiarism-text-before-submit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PlagiarismCheck.org `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plagiarismCheckorg/actions/validate-plagiarism-text-before-submit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plagiarismCheckorg/actions/validate-plagiarism-text-before-submit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Plain text content to validate before submitting a plagiarism check. The official docs require at least 80 characters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hash": "string",
      "pages": 1,
      "success": true,
      "warning": "string",
      "words": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hash` | string |  |
| `pages` | number |  |
| `success` | boolean |  |
| `warning` | string |  |
| `words` | number |  |

## Native endpoint

Through the native PlagiarismCheck.org API, this operation is `POST /api/v1/text/validate` (base URL `https://plagiarismcheck.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-plagiarism-text-before-submit.md) for the provider-specific parameters and requirements.

