# 1001fx: Filter Array

Filters an array by a comparison operator.

```
POST https://connect.mindcloud.co/v2/universal/apps/fx/actions/filter-array/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1001fx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fx/actions/filter-array/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "criteria": "string",
    "data[]": [
      "string"
    ],
    "queryField": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fx/actions/filter-array/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "criteria": "string",
      "data[]": ["string"],
      "queryField": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `criteria` | string | yes | Value to compare against when filtering. |
| `data[]` | array | yes | Array of objects to filter. |
| `ignoreCase` | boolean | no | Whether string filtering should ignore case. |
| `operator` | string | no | Operator used for the filter comparison. |
| `queryField` | string | yes | Field name to evaluate in each array item. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native 1001fx API returns.

## Native endpoint

Through the native 1001fx API, this operation is `POST /array/filterarray` (base URL `https://api.1001fx.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/filter-array.md) for the provider-specific parameters and requirements.

