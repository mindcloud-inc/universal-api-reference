# SE Ranking Project: List Project Search Engines

Retrieves search engine configurations for a project in SE Ranking.

```
POST https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/list-project-search-engines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Project `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/list-project-search-engines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "site_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/list-project-search-engines/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "site_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `site_id` | list<number> | yes | Project site identifier from SE Ranking. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "item": {
        "keywordCount": 1,
        "langCode": "string",
        "mergeMap": 1,
        "paidResults": 1,
        "regionId": 1,
        "searchEngineId": 1,
        "siteEngineId": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `item` | object |  |
| `item.keywordCount` | number |  |
| `item.langCode` | string |  |
| `item.mergeMap` | number |  |
| `item.paidResults` | number |  |
| `item.regionId` | number |  |
| `item.searchEngineId` | number |  |
| `item.siteEngineId` | number |  |

## Native endpoint

Through the native SE Ranking Project API, this operation is `GET /sites/:site_id/search-engines` (base URL `https://api4.seranking.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-search-engines.md) for the provider-specific parameters and requirements.

