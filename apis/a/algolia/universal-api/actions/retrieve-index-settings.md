# Algolia: Retrieve Index Settings

Retrieves all index settings from Algolia.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-index-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-index-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indexName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-index-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indexName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indexName` | string | yes | The name of the Algolia index. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributesForFaceting": [
        "string"
      ],
      "hitsPerPage": 1,
      "maxValuesPerFacet": 1,
      "paginationLimitedTo": 1,
      "ranking": [
        "string"
      ],
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributesForFaceting` | array<string> |  |
| `hitsPerPage` | number |  |
| `maxValuesPerFacet` | number |  |
| `paginationLimitedTo` | number |  |
| `ranking` | array<string> |  |
| `version` | number |  |

## Native endpoint

Through the native Algolia API, this operation is `GET /1/indexes/:indexName/settings` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-index-settings.md) for the provider-specific parameters and requirements.

