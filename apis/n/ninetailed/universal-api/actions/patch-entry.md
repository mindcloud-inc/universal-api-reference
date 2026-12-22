# Ninetailed: Patch Entry



```
POST https://connect.mindcloud.co/v2/universal/apps/ninetailed/actions/patch-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninetailed `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetailed/actions/patch-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string",
    "environmentId": "master",
    "entryId": "string",
    "version": 1,
    "patches[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninetailed/actions/patch-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "string",
      "environmentId": "master",
      "entryId": "string",
      "version": 1,
      "patches[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `spaceId` | string | yes | Contentful space ID. |
| `environmentId` | string | yes | Contentful environment ID, such as master. Default: `master`. |
| `entryId` | string | yes | Entry ID to patch. |
| `version` | number | yes | Current Contentful entry version for X-Contentful-Version. |
| `patches[]` | array<object> | yes | JSON Patch operations to apply to the entry. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ninetailed API returns.

## Native endpoint

Through the native Ninetailed API, this operation is `PATCH /spaces/:spaceId/environments/:environmentId/entries/:entryId` (base URL `https://api.contentful.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/patch-entry.md) for the provider-specific parameters and requirements.

