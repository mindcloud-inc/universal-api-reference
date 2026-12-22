# HigherGov: List Opportunities

Retrieves government opportunities from HigherGov.

```
POST https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-opportunities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HigherGov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-opportunities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-opportunities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agencyKey` | string | no | HigherGov Agency key |
| `capturedDate` | string | no | Date the opportunity was added to HigherGov |
| `oppKey` | string | no | HigherGov opportunity key |
| `postedDate` | string | no | Date the opportunity was posted in YYYY-MM-DD format |
| `searchId` | string | no | HigherGov SearchID |
| `sourceId` | string | no | Source opportunity ID |
| `sourceType` | string | no | Opportunity source type (sam, dibbs, sbir, grant, sled) |
| `versionKey` | string | no | HigherGov opportunity version key |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agency": {},
      "ai_summary": "string",
      "captured_date": "string",
      "description_text": "string",
      "document_path": "string",
      "due_date": "string",
      "opp_cat": "string",
      "opp_key": "string",
      "path": "string",
      "posted_date": "string",
      "source_id": "string",
      "source_type": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agency` | object |  |
| `ai_summary` | string |  |
| `captured_date` | string |  |
| `description_text` | string |  |
| `document_path` | string |  |
| `due_date` | string |  |
| `opp_cat` | string |  |
| `opp_key` | string |  |
| `path` | string |  |
| `posted_date` | string |  |
| `source_id` | string |  |
| `source_type` | string |  |
| `title` | string |  |

## Native endpoint

Through the native HigherGov API, this operation is `GET /api-external/opportunity/` (base URL `https://www.highergov.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-opportunities.md) for the provider-specific parameters and requirements.

