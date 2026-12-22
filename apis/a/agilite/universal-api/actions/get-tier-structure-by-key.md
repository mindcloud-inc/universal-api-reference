# Agilite: Get Tier Structure By Key

Retrieves tier structure profiles from Agilite by tier keys.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-tier-structure-by-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agilite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-tier-structure-by-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tierKeys": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-tier-structure-by-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tierKeys": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tierKeys` | string | yes | Comma-separated tier structure keys to retrieve. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeMetaData` | boolean | no | Whether to include tier metadata. Default: `true`. |
| `includeTierEntries` | boolean | no | Whether to include tier entries. Default: `true`. |
| `includeValues` | boolean | no | Whether to include tier values. Default: `true`. |
| `valuesOutputFormat` | list | no | Value output format. Default: `json`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Agilite API returns.

## Native endpoint

Through the native Agilite API, this operation is `GET /tierstructures/getTierByKey` (base URL `https://api.agilite.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tier-structure-by-key.md) for the provider-specific parameters and requirements.

