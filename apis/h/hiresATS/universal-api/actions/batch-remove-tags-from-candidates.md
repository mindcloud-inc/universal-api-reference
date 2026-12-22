# 100Hires ATS: Batch Remove Tags From Candidates

Removes tags from multiple candidates in 100Hires ATS.

```
POST https://connect.mindcloud.co/v2/universal/apps/hiresATS/actions/batch-remove-tags-from-candidates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 100Hires ATS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiresATS/actions/batch-remove-tags-from-candidates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": [
      1
    ],
    "tags[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hiresATS/actions/batch-remove-tags-from-candidates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": [1],
      "tags[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<number> | yes | Candidate IDs to untag, up to 100 per request. |
| `tags[]` | array<string> | yes | Tag names to remove from all listed candidates. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native 100Hires ATS API returns.

## Native endpoint

Through the native 100Hires ATS API, this operation is `DELETE /candidates/batch/tags` (base URL `https://api.100hires.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-remove-tags-from-candidates.md) for the provider-specific parameters and requirements.

