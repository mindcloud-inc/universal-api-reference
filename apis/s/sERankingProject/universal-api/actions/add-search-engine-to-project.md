# SE Ranking Project: Add Search Engine To Project

Creates a project search engine in SE Ranking.

```
POST https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/add-search-engine-to-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Project `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/add-search-engine-to-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "search_engine_id": 1,
    "site_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sERankingProject/actions/add-search-engine-to-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "search_engine_id": 1,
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
| `lang_code` | string | no |  |
| `region_id` | number | no |  |
| `search_engine_id` | number | yes |  |
| `site_id` | list<number> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "siteEngineId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `siteEngineId` | number |  |

## Native endpoint

Through the native SE Ranking Project API, this operation is `POST /sites/:site_id/search-engines` (base URL `https://api4.seranking.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-search-engine-to-project.md) for the provider-specific parameters and requirements.

