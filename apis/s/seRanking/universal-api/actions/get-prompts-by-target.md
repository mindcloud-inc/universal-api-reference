# SE Ranking Data: Get prompts by target

Retrieves prompts by target from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-prompts-by-target/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-prompts-by-target/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "engine": "chatgpt",
    "scope": "domain",
    "source": "us",
    "target": "seranking.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-prompts-by-target/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "engine": "chatgpt",
      "scope": "domain",
      "source": "us",
      "target": "seranking.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | string | no | End date in YYYY-MM-DD format. |
| `engine` | list<string> | yes | Engine identifier (for example: chatgpt). One of: `ai_overview`, `chatgpt`. Example: `chatgpt`. |
| `fields` | string | no | Comma-separated fields to include. |
| `scope` | list<string> | yes | Analysis scope (for example: domain). One of: `base_domain`, `domain`, `exact_url`, `path`, `subdomain`. Example: `domain`. |
| `sort` | string | no | Comma-separated sort fields with direction (for example: date:desc). |
| `source` | string | yes | Regional source code (for example: us). Example: `us`. |
| `startDate` | string | no | Start date in YYYY-MM-DD format. |
| `target` | string | yes | Target domain or URL (for example: seranking.com). Example: `seranking.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "prompts": [
        {
          "answer": {
            "links": [
              "https://example.com"
            ],
            "text": "string"
          },
          "prompt": "string",
          "type": "string",
          "volume": 1
        }
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string | Snapshot/reporting date. |
| `prompts` | array<object> | Prompt rows with answer metadata. |
| `prompts[].answer` | object |  |
| `prompts[].answer.links` | array<string> |  |
| `prompts[].answer.text` | string |  |
| `prompts[].prompt` | string |  |
| `prompts[].type` | string |  |
| `prompts[].volume` | number |  |
| `total` | number | Total matching prompts. |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /ai-search/prompts-by-target` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-prompts-by-target.md) for the provider-specific parameters and requirements.

