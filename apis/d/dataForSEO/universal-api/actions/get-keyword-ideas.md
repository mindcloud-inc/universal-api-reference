# DataForSEO: Get Keyword Ideas

Retrieves keyword idea data from DataForSEO.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-keyword-ideas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForSEO `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-keyword-ideas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keywords[]": [
      "string"
    ]
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-keyword-ideas/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keywords[]": ["string"]
    },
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
| `keywords[]` | array<string> | yes | Seed keywords used to generate new keyword ideas. |
| `location_name` | string | no | Location context for the DataForSEO Labs analysis. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language_code` | string | no | Language code for the analysis context. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avgBacklinksInfo": {},
      "keyword": "string",
      "keywordInfo": {},
      "keywordProperties": {},
      "languageCode": "string",
      "locationCode": 1,
      "searchIntentInfo": {},
      "seType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avgBacklinksInfo` | object | Average backlink metrics for ranking pages when available. |
| `keyword` | string | Suggested keyword returned by DataForSEO. |
| `keywordInfo` | object | Keyword metrics such as search volume and competition. |
| `keywordProperties` | object | Additional keyword properties returned by the provider. |
| `languageCode` | string | Provider language code used for the keyword idea. |
| `locationCode` | number | Provider location code used for the keyword idea. |
| `searchIntentInfo` | object | Search intent classification returned for the keyword. |
| `seType` | string | Search engine type for the keyword-ideas record. |

## Native endpoint

Through the native DataForSEO API, this operation is `POST /v3/dataforseo_labs/google/keyword_ideas/live.ai` (base URL `https://api.dataforseo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-keyword-ideas.md) for the provider-specific parameters and requirements.

