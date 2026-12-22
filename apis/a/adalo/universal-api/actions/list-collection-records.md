# Adalo: List Collection Records

Retrieves records from a specific Adalo collection.

```
POST https://connect.mindcloud.co/v2/universal/apps/adalo/actions/list-collection-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Adalo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adalo/actions/list-collection-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "collectionId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adalo/actions/list-collection-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "collectionId": "string"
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
| `appId` | string | yes | The Adalo app ID that owns the collection. |
| `collectionId` | string | yes | The collection ID to read records from. |
| `filterKey` | string | no | Optional single-value collection field to filter by. Use Number, Text, Boolean, or Date properties only. |
| `filterValue` | string | no | Optional value for the filter field. Must match the selected single-value property format. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Adalo API returns.

## Native endpoint

Through the native Adalo API, this operation is `GET /v0/apps/:appId/collections/:collectionId` (base URL `https://api.adalo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-collection-records.md) for the provider-specific parameters and requirements.

